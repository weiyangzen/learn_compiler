# Research: sources/linux/fs/binfmt_script.c

## Purpose
This file implements the kernel binary-format handler for scripts beginning with `#!`. It parses the shebang line, rewrites the exec argument list so the interpreter becomes the program, opens the interpreter, and asks the exec core to restart loading through that interpreter.

## Important APIs/Data Structures
- `script_format` is the registered `struct linux_binfmt` with `.load_binary = load_script`.
- `load_script()` is the only substantive loader function.
- Helper parsers `spacetab()`, `next_non_spacetab()`, and `next_terminator()` operate over `bprm->buf` without assuming NUL termination.
- `linux_binprm` fields used include `buf`, `interp`, `interp_flags`, `argc`, and `interpreter`.

## Control Flow
`load_script()` first rejects files whose first two bytes are not `#!`. It finds the end of the shebang line or, for a truncated buffer, verifies that the interpreter path is not truncated. It trims trailing spaces/tabs, skips leading spaces/tabs, extracts the interpreter name and optional single argument, and rejects inaccessible script paths signaled by `BINPRM_FLAGS_PATH_INACCESSIBLE`.

After parsing, it removes the original `argv[0]`, pushes the script filename, optional interpreter argument, and interpreter path in reverse order using `copy_string_kernel()`, updates the interpreter name with `bprm_change_interp()`, opens it using `open_exec()`, and stores the resulting file in `bprm->interpreter`.

## Dependencies
The file depends on the exec/binfmt framework, VFS executable opening, kernel string helpers, module/init macros, and argument-copy helpers from the exec core.

## Integration Points
Registration occurs at `core_initcall(init_script_binfmt)` via `register_binfmt(&script_format)`, with module exit unregistering it. The loader integrates with other binfmt handlers by setting `bprm->interpreter`, causing exec to retry loading with the interpreter file. It also cooperates with `binfmt_misc` through `bprm_change_interp()` and preserve-argv0 flags.

## Risks
- `bprm->buf` may be unterminated; parser correctness depends on bounded scans and careful truncation checks.
- Interpreter paths must not be silently truncated, but optional arguments may be truncated by design.
- Scripts referenced through close-on-exec file descriptors can become inaccessible to the interpreter and are rejected with `-ENOENT`.
- Argument rewriting happens in reverse-stack order; failures must preserve exec error semantics.

## Test/Build Signals
Build signal is successful inclusion of the script binfmt module/built-in handler. Runtime signals include executing simple shebang scripts, scripts with spaces/tabs, scripts with one optional interpreter argument, malformed or empty shebang lines, overlong interpreter paths, and `/dev/fd`/close-on-exec inaccessible script cases.
