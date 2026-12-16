# `gitpy` — Complete User Guide & Function Reference

Below is a full markdown reference explaining what `gitpy` can do, organized by **user usage scenarios** and a **complete function reference**.

---

# Part 1 — What `gitpy` Is

`gitpy` is a **command-line workflow tool** for collaborating with an AI on code repositories. It solves three problems:

1. **Context Export** — Sends exact project files to the AI in token-efficient chunked `.txt` parts.
2. **Patch Application** — Applies AI-generated edits atomically using a compact `@ file` + `<<< === >>>` syntax.
3. **Build & Run** — Compiles and runs Rust (`Cargo.toml`) and C/C++ (`CMakeLists.txt` + Ninja) projects from any nested subfolder.

It works identically across **Linux, macOS, and Windows** and integrates with **Fish, Zsh, Bash, PowerShell, and cmd.exe**.

---

# Part 2 — User Usage Scenarios

## 2.1 First-Time Setup

```bash
python /path/to/gitpy.py
```

- Detects OS + shell automatically.
- Installs the `gitpy` command globally.
- Configures clipboard backends (`wl-copy`/`xclip`/`xsel`, `pbcopy`, `Set-Clipboard`/`clip`).
- **Activation:** Fish works immediately; Zsh/Bash need `source ~/.zshrc` or a new terminal; PowerShell needs a new window; cmd.exe needs `%USERPROFILE%\.gitpy_shim` added to `PATH`.

Explicit re-install:

```bash
gitpy --install-shell      # re-detect OS/shell and update
gitpy --install-fish       # Fish only
```

---

## 2.2 Requesting Context From the AI's Perspective

The AI asks **you** to run the narrowest possible export:

```bash
gitpy export src/login.rs                    # single file (lowest token cost)
gitpy export src/ui/*                        # subfolder
gitpy export src/auth.rs Cargo.toml          # multiple targets
gitpy export --max_file_size=12000 src/*     # custom part size
gitpy export -b64 src/*                      # include binaries as Base64
```

**What happens:**
- A `tree`-style directory listing is written at the top of `part1.txt`.
- Text files are written into `gitpy/export/<timestamp>/part1.txt`, `part2.txt`, etc.
- Default **5,000 characters per part** (minimum 200). Files are never truncated — they overflow to the next part.
- Very large files are split with `(chunk N)` headers.
- Binary files are **skipped** unless `-b64` is passed (then encoded as `=== FILE: path [BASE64] ===`).

**Export flags:**

| Flag | Effect |
| :--- | :--- |
| `--max_file_size=<n>` | Per-part character cap (aliases: `--file_max_size`, `--maxfilesize`, `--max-file-size`) |
| `-b64` / `--base64` | Include binary files as Base64 blocks |
| *(none)* | 5,000 chars/part, text only |

---

## 2.3 Applying AI Patches

Three input modes:

```bash
gitpy apply                       # from clipboard (copy the AI reply first)
gitpy apply path/to/patch.df      # from a single .df file
gitpy apply path/to/patches/      # from a folder of .df files
```

**Optional flags:**

| Flag | Effect |
| :--- | :--- |
| `--check` | Dry-run — validate without modifying files |
| `--force` | Overwrite existing files without `[o/i/A]` prompt |
| `-b64` / `--base64` | Decode Base64-encoded patch input first |

**Patch file header:**

```text
#define feat_login_screen_v1
```

- Applied `#define` IDs are logged to `gitpy/.wrdf`.
- **Duplicate `#define` IDs** (already applied or within the same folder) → immediate error.
- Failed `.df` patch → rollback + structured report + clipboard copy + 5-second wait; **not** logged to `.wrdf`.

**Clipboard mode (`gitpy apply` with no args) — Smart Skipping (v0.5.0):**
- Non-text clipboards (screenshots, PNG/JPEG/GIF) → falls back to next backend instead of crashing.
- Edit blocks targeting **non-existent files are skipped** (`[SKIP]`), so you can safely copy an AI reply that contains example blocks.
- If **all** blocks are skipped → helpful error.
- File/folder `.df` mode is **strict** — missing targets fail the batch.

---

## 2.4 Compiling & Running

Works from any nested subfolder — walks up to the outer project root.

| Command | Action |
| :--- | :--- |
| `gitpy compile` / `gitpy build` | Detect `Cargo.toml` or `CMakeLists.txt`, compile (`cargo check` + `cargo build`, or `cmake -G Ninja`) |
| `gitpy compile --run` / `-r` | Compile and run the resulting binary (Rust or CMake+Ninja) |
| `gitpy compile --release` | Release mode |
| `gitpy compile --clean` | Clear build artifacts first |
| `gitpy compile -- <args>` | Forward `<args>` to the compiled binary (use with `--run`) |
| `gitpy compile --help` / `-h` | Show all build options |

**On compile failure:**
1. Compiler output streams live **and** is captured internally.
2. Structured report written to `gitpy/error/<timestamp>/error.txt`.
3. Same content **copied to clipboard**.
4. Waits **5 seconds**, exits non-zero.

Paste the clipboard into the AI chat for an immediate fix.

---

## 2.5 Other Daily Commands

| Command | Purpose |
| :--- | :--- |
| `gitpy undo` | Rollback the last applied patch batch (restores edited/moved/copied/deleted files/folders) |
| `gitpy diff` | Show `git diff` |
| `gitpy find <name_or_glob>` | Search files/folders in the repo |
| `gitpy --install-shell` | Re-detect OS/shell, install/update integration |
| `gitpy --install-fish` | Fish integration only |
| `gitpy --version` / `-v` | Show version (`0.5.0`) |
| `gitpy --help` / `-h` | Full command reference |

---

## 2.6 Typical End-to-End Loop

1. **AI asks:** "Run `gitpy export src/login.rs`"
2. **You run it** → AI reads the export.
3. **AI replies with a patch** (a `#define` + `@ file` + `<<< === >>>` block).
4. **You copy the reply** → run `gitpy apply`.
5. **Build:** `gitpy compile -r`.
6. **On error:** paste the auto-copied clipboard report back to the AI.
7. **On success:** optionally `gitpy undo` to revert, or keep going.

---

# Part 3 — Complete Function Reference

## 3.1 `gitpy export`

**Syntax:** `gitpy export [flags] <path_or_glob> [<path_or_glob> ...]`

**What it does:** Builds a `tree` listing + chunked text export under `gitpy/export/<timestamp>/`.

**Flags:**
- `--max_file_size=<n>` (min 200) — per-part character cap
- `-b64` / `--base64` — include binaries as Base64
- Default: 5,000 chars/part, text only

**Behavior details:**
- Files overflow to `partN.txt` rather than being truncated.
- Large files split with `(chunk N)` headers.
- `-b64` wraps at 76 chars and preserves `[BASE64]` markers across chunks.
- `-b64` on a text-only project produces byte-identical output to plain export.

---

## 3.2 `gitpy apply`

**Syntax:** `gitpy apply [flags] [source]`

**Sources:**
- *(none)* → clipboard
- `patch.df` → single file
- `folder/` → folder of `.df` files
- `-b64 -` → stdin (Base64)
- `-b64 "..."` → inline Base64
- `-b64 file.b64` → Base64 file
- `-b64 folder/` → folder of Base64 `.df` files

**Flags:**
- `--check` — dry-run
- `--force` — overwrite without prompt
- `-b64` / `--base64` — decode Base64 first

**Behavior:**
- Logs applied `#define` IDs to `gitpy/.wrdf`.
- Duplicate `#define` → immediate error.
- Failure → rollback + `gitpy/error/<timestamp>/error.txt` + clipboard copy + 5s wait.
- Clipboard mode: skips blocks targeting non-existent files; falls back on non-text clipboards.
- File/folder mode: strict — missing targets fail the batch.

---

## 3.3 `gitpy compile` / `gitpy build`

**Syntax:** `gitpy compile [flags] [-- <binary_args>]`

**Flags:**
- `--run` / `-r` — run binary after build
- `--release` — release mode
- `--clean` — clear build artifacts
- `--help` / `-h` — show options
- `-- <args>` — forward args to binary

**Behavior:**
- Walks up to `Cargo.toml` or `CMakeLists.txt`.
- Rust → `cargo check` + `cargo build`.
- C/C++ → `cmake -G Ninja` + `ninja`.
- Failure → live stream + `gitpy/error/<timestamp>/error.txt` + clipboard copy + 5s wait.

---

## 3.4 `gitpy undo`

Rolls back the **last applied patch batch** — restores edited, moved, copied, or deleted files/folders.

---

## 3.5 `gitpy diff`

Shows `git diff` for the repository.

---

## 3.6 `gitpy find <name_or_glob>`

Searches files and folders in the repository by name or glob.

---

## 3.7 Setup & Info Commands

| Command | Purpose |
| :--- | :--- |
| `python gitpy.py` | First-run setup — auto-detect OS/shell, install global command |
| `gitpy --install-shell` | Re-detect OS/shell, install/update integration |
| `gitpy --install-fish` | Fish integration only |
| `gitpy --version` / `-v` | Print version (`0.5.0`) |
| `gitpy --help` / `-h` | Print full command reference |

---

# Part 4 — Patch Block Syntax Reference

## 4.1 Core Structure

```text
@ path/to/file.rs
<<<
exact existing lines from the file
===
replacement lines
>>>
```

**Delimiters (each on its own line):**
- `<<<` — search block start (exact match)
- `===` — separator
- `>>>` — block end

**Strict rules:**
1. `@ <relative-path>` header required.
2. `<<<` must match **exactly one** location — zero matches or multiple matches = immediate failure.
3. Whitespace/indentation inside `<<<` must match byte-for-byte.
4. Keep `<<<` context minimal (1–3 lines) but unique.
5. Multiple edits to one file → separate `@` blocks, top-to-bottom.
6. **No placeholders** like `// ... existing code ...` inside `<<<`.

## 4.2 Editing Existing Code

```text
#define update_tui_title_style
@ src/tui.rs
<<<
        .title(Span::styled(format!("[ {} ]", title), Style::default().fg(Color::Cyan)))
===
        .title(Span::styled(format!(" {} ", title), Style::default().fg(Color::Black).bg(Color::Cyan)))
>>>
```

## 4.3 Deleting Code

Leave replacement empty:

```text
@ src/mainmenu.rs
<<<
    // Unused helper comment
    let unused_var = 0;
===
>>>
```

## 4.4 Adding New Code

Anchor on 1 existing line, keep it in `===` plus new lines:

```text
@ src/login.rs
<<<
    let frame_area = frame.area();
===
    let frame_area = frame.area();
    let centered = centered_rect(60, 40, frame_area);
>>>
```

## 4.5 Creating a New File

Empty `<<<`, contents in `===`:

```text
@ src/utils.rs
<<<
===
pub fn format_title(title: &str) -> String {
    format!(" {} ", title)
}
>>>
```

## 4.6 `!` File & Folder Commands

Place on their own lines before/between edit blocks.

| Action | Syntax | Example |
| :--- | :--- | :--- |
| Create folder | `! mkdir <dir>` | `! mkdir src/ui/components` |
| Move / Cut / Rename | `! mv <src> -> <dst>` | `! mv src/old.rs -> src/ui/new.rs` |
| Copy | `! cp <src> -> <dst>` | `! cp src/theme.rs -> src/theme_copy.rs` |
| Delete | `! rm <path>` | `! rm src/unused.rs` |
| Enter folder (scope) | `! cd <dir>` | `! cd src/ui` |
| Go up / to root | `! cd ..` / `! cd /` | `! cd ..` / `! cd /` |

## 4.7 Combined Example — Move, Enter, Edit, Return

```text
! mkdir src/screens
! mv src/login.rs -> src/screens/login.rs
! cd src/screens

@ login.rs
<<<
    pub fn draw(f: &mut Frame) {
===
    pub fn draw_login(f: &mut Frame) {
>>>

! cd /
```

## 4.8 Copy & Edit the Copy

```text
! cp src/login.rs -> src/register.rs

@ src/register.rs
<<<
        .title(Span::styled("[ Login ]", Style::default().fg(theme.accent)))
===
        .title(Span::styled("[ Register ]", Style::default().fg(theme.accent)))
>>>
```

## 4.9 Delete a File/Folder

```text
! rm src/old_screen.rs
```

---

# Part 5 — Base64 Mode (`-b64` / `--base64`)

Use when clipboard encoding, terminal escaping, or binary files are problematic. Prefer plain text for ordinary code edits (Base64 adds token overhead).

## 5.1 `gitpy apply -b64`

| Input source | Command |
| :--- | :--- |
| Clipboard (Base64 text) | `gitpy apply -b64` |
| `stdin` | `gitpy apply -b64 -`<br>`base64 -w0 patch.df \| gitpy apply -b64` |
| File of Base64 | `gitpy apply -b64 patch.df.b64` |
| Inline Base64 string | `gitpy apply -b64 "cGF0Y2ggY29udGVudA=="` |
| Folder of Base64 `.df` files | `gitpy apply -b64 path/to/patches/` |

- `--check` and `--force` still work.
- `#define` tracking applies to file/folder sources; clipboard/stdin/inline follow clipboard behavior (not recorded).
- Newlines, spaces, and tabs inside the payload are ignored (wrapped or single-line both work).

## 5.2 `gitpy export -b64`

```bash
gitpy export -b64 src/*
gitpy export -b64 --max_file_size=12000 .
```

- Text files → plain text (unchanged).
- Binary files → `=== FILE: path [BASE64] ===` blocks, wrapped at 76 chars.
- `(chunk N)` headers preserve `[BASE64]` markers across splits.
- No-op on text-only projects.

## 5.3 End-to-End Base64 Workflow

```bash
# Encode a patch once:
base64 -w0 my_patch.df > my_patch.df.b64

# Apply over SSH / browsers / chat widgets:
gitpy apply -b64 my_patch.df.b64

# Dry-run:
gitpy apply -b64 --check my_patch.df.b64

# Pipe:
cat my_patch.df.b64 | gitpy apply -b64 -

# Folder of encoded patches:
gitpy apply -b64 patches/
```

## 5.4 Base64 Failure Handling

Corrupt/empty/non-UTF-8 input →
1. Prints `[ERROR] Failed to decode base64 input: ...`
2. Logs to `gitpy/error/<timestamp>/error.txt`
3. Copies report to clipboard
4. Waits 5 seconds, exits

---

# Part 6 — Error Reports & Clipboard Flow

Every failure (apply, compile, Base64 decode) produces:

```text
gitpy/error/<YYYY-MM-DD_HH-MM-SS>/error.txt
```

**Report structure:**
- `SUMMARY` — what failed
- `DETAILS` — line numbers, similarity ratio, raw compiler output, etc.
- `HOW TO FIX` — actionable guidance

**Automatic actions:**
- Same content **copied to clipboard** (`wl-copy`/`xclip`/`xsel`, `pbcopy`, or `Set-Clipboard`/`clip`).
- **5-second wait**, then non-zero exit.

**Usage:** paste the clipboard into the AI chat for an immediate fix.

---

# Part 7 — Common Failure Causes (Avoid These)

| Cause | Fix |
| :--- | :--- |
| Stale file state | Always `gitpy export <path>` before editing unseen files |
| Duplicate `#define` IDs | Use unique IDs per `.df` file |
| Wrong indentation | Rust repo uses **4-space** indentation — never tabs or 2 spaces |
| Ambiguous `<<<` block | Add 1–2 more surrounding lines |
| Cut-off AI output (missing `>>>`) | Re-request the incomplete block |
| Copied a screenshot instead of text | Use a `.df` file: `gitpy apply path/to/patch.df` |
| Placeholder text inside `<<<` | Never write `// ... existing code ...` — must be exact bytes |
| Multiple `<<<` matches | Add more unique context lines |

---

# Part 8 — Platform & Shell Integration Summary

| OS / Shell | What's Configured | Activation |
| :--- | :--- | :--- |
| Linux/macOS — Fish | `~/.config/fish/functions/gitpy.fish` | Immediate |
| Linux/macOS — Zsh | `~/.zshrc` wrapper block | `source ~/.zshrc` or new terminal |
| Linux/macOS — Bash | `~/.bashrc` / `~/.bash_profile` wrapper | `source` or new terminal |
| Windows — PowerShell | `Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1` | New PowerShell window |
| Windows — cmd.exe | `%USERPROFILE%\.gitpy_shim\gitpy.cmd` | Add `.gitpy_shim` to User `PATH` |

**Clipboard backends:** `wl-paste`/`wl-copy`, `xclip`, `xsel` (Linux); `pbpaste`/`pbcopy` (macOS); `Get-Clipboard`/`Set-Clipboard`/`clip` (Windows).

---

# Part 9 — Runtime Behavior (v0.5.0 Highlights)

- **Screen cleared** at the start of every command.
- **Failure flow:** structured report → clipboard copy → 5-second wait → exit non-zero.
- **Smart clipboard mode:** non-existent target files are skipped (`[SKIP]`) instead of failing; non-text clipboards fall back to next backend; clipboard preserved on failure for immediate retry.
- **All-skipped** → helpful error with hint.

---

# Part 10 — Token-Saving Rules for the AI (Contract)

These are **obligations on the AI**, worth knowing as a user because they explain the expected reply format:

1. **Request minimal context** — `gitpy export` only the exact file(s)/subfolder needed.
2. **Patch-only replies** — output **only** valid `gitpy` blocks inside a single code block; no full files, no unchanged functions, no long explanations.
3. **Minimal `<<<` anchors** — 1–3 lines of context, never 20+.
4. **Never write example blocks** in replies — `gitpy apply` parses every `@` + `<<< === >>>` block, so fake blocks break real edits.
5. **Split large changes** — patches > ~150 lines become sequential `#define step_1`, `#define step_2`, etc., to avoid `>>>` truncation.
6. **Always include `#define`** at the start of every patch response.

---

# Part 11 — Quick Cheat Sheet

```bash
# Setup
python gitpy.py                     # first-run install
gitpy --install-shell               # re-install integration

# Context
gitpy export src/login.rs           # export one file
gitpy export src/ui/*               # export a folder
gitpy export --max_file_size=12000 src/*   # bigger parts
gitpy export -b64 src/*             # include binaries

# Apply
gitpy apply                         # from clipboard
gitpy apply patch.df                # single .df file
gitpy apply patches/                # folder of .df files
gitpy apply --check patch.df        # dry-run
gitpy apply --force patch.df        # overwrite without prompt
gitpy apply -b64 patch.df.b64       # Base64 input

# Build & run
gitpy compile                       # build project
gitpy compile -r                    # build and run
gitpy compile --release             # release mode
gitpy compile --clean               # clean first
gitpy compile -- --help             # forward args to binary

# Utilities
gitpy undo                          # rollback last patch batch
gitpy diff                          # show git diff
gitpy find login                    # find files/folders
gitpy --version                     # show version 0.5.0
gitpy --help                        # full command reference
```

---

**Version:** `0.5.0` — covers context export, atomic patching, cross-platform builds, undo/diff/find utilities, Base64 mode, structured error + clipboard flow, and shell integration for Fish, Zsh, Bash, PowerShell, and cmd.exe.
