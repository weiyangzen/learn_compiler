# Research: sources/linux/scripts/unifdef.c

## Purpose

`unifdef.c` is a standalone source-filtering tool that removes or preserves C preprocessor conditional regions according to symbols supplied on the command line. It supports symbol listing, in-place output, comment-aware parsing, limited `#if` expression evaluation, blank-line preservation/compression, and compatibility flags used by kernel build scripts.

## Important APIs and Data Structures

- `Linetype`, `Ifstate`, `Comment_state`, and `Line_state` model parsed directive type, conditional nesting state, lexical comment/string state, and whether a line may still be a preprocessor directive.
- `trans_table[IS_COUNT][LT_COUNT]` is the central state-machine dispatch table. It maps current conditional state plus parsed line type to action functions such as `Ftrue()`, `Pelif()`, `Dendif()`, and error handlers.
- Symbol state is kept in `symname[]`, `value[]`, `ignore[]`, and `nsyms`, populated by `addsym()` from `-D`, `-U`, `-iD`, and `-iU`.
- `eval_ops[]`, `eval_table()`, `eval_unary()`, and `ifeval()` implement a small integer preprocessor-expression evaluator for `!`, parentheses, numbers, `defined`, identifiers, comparisons, equality, `&&`, and `||`.
- Output and overwrite handling uses `input`, `output`, `ofilename`, `overwriting`, `tempname`, `flushline()`, `closeout()`, and `done()`.

## Control Flow

`main()` parses options, opens input/output, detects same-file overwrite and creates a temporary file when necessary, then calls `process()`. `process()` repeatedly calls `parseline()` and dispatches the result through `trans_table[ifstate[depth]][lineval]`.

`parseline()` reads one logical line into `tline`, detects newline style, uses `skipcomment()` to ignore comments/literals when not in text mode, identifies preprocessor keywords, evaluates `#if`/`#elif` expressions, and marks multi-line/comment-interrupted directives as dodgy. The state-machine action then prints, drops, edits, nests, unnests, or errors. Some transitions rewrite `#elif` to `#if`, `#else`, or `#endif` to preserve syntactic nesting after removed branches.

## Dependencies

The tool depends only on libc/POSIX headers: file I/O, `getopt`, `stat`/`fstat`, `mkstemp`, `fdopen`, `fchmod`, `rename`, diagnostics from `<err.h>`, and character/string helpers. It does not use kernel headers directly.

## Integration Points

In the kernel tree this is a build-support utility for preprocessing source-like files without invoking a full C preprocessor. It integrates through command-line behavior: build scripts can pass `-D`/`-U` symbol facts, request symbol lists with `-s`/`-S`, preserve line numbers with `-n`, and write transformed output with `-o`.

## Risks

The state machine is compact but brittle: incorrect line classification can drop active code or leave malformed conditional blocks. The expression evaluator is intentionally limited and returns unknown for unsupported syntax, so changing strict/constant evaluation behavior may affect generated files. Comment parsing carries state across lines and explicitly calls out buffer-splitting limitations. In-place writes rely on successful temp-file creation, flush, close, and rename.

## Test and Build Signals

Useful signals include compiling the tool with host CFLAGS, exercising nested `#if/#elif/#else/#endif` combinations, CRLF input, dodgy multi-line comments, `-k` constant evaluation, `-K` strict logic, `-b`/`-B` output formatting, `-s`/`-S` symbol output, and same-file `-o` overwrite paths. A build failure in host tools or malformed generated output from scripts using `unifdef` would point back to this file.
