# Research: sources/linux/arch/powerpc/xmon/nonstdio.c

## Purpose
This file implements xmon’s minimal console I/O layer without relying on the standard C library. It provides paginated output, line-buffered input editing, and printf-style formatting on top of firmware/debug console hooks.

## Important APIs/data structures
- Pagination state:
  - `paginating`
  - `paginate_skipping`
  - `paginate_lpp`
  - `paginate_pos`
- Public APIs:
  - `xmon_start_pagination()`
  - `xmon_end_pagination()`
  - `xmon_set_pagination_lpp()`
  - `xmon_putchar()`
  - `xmon_gets()`
  - `xmon_printf()`
  - `xmon_puts()`
- Internal helpers:
  - `xmon_readchar()`
  - `xmon_write()`
  - `xmon_getchar()`
- Input buffer:
  - static `line[256]`, `lineptr`, `lineleft`

## Control flow
- Output path:
  - `xmon_printf()` formats into a static 1 KiB buffer with `vsnprintf()` and passes it to `xmon_write()`.
  - `xmon_write()` writes through `udbg_write()`, but when pagination is enabled it counts newline-delimited lines, prompts after `paginate_lpp`, and reacts to user input:
    - `a`: disable pagination
    - `q`: skip remaining output
    - any other key: continue one page
  - `xmon_putchar()` normalizes newlines to CRLF and writes one byte.
- Input path:
  - `xmon_getchar()` fills a line buffer from `udbg_getc`, echoing characters, handling backspace and Ctrl-U erase, and terminating on CR/LF or EOF/Ctrl-D.
  - `xmon_gets()` copies buffered characters into the caller buffer until newline or capacity.
- Fallback behavior:
  - If `xmon_printf()` sees formatted output but `xmon_write()` returns `0`, it falls back to `pr_cont()`, explicitly marked “dangerous”.

## Dependencies
- PowerPC debug I/O hooks from `asm/udbg.h`: `udbg_getc` and `udbg_write`.
- `vsnprintf`, `strlen`, `strchr`, and kernel printing support.
- Included header `nonstdio.h` remaps `printf`/`putchar` for sibling sources.

## Integration points
- Supplies the I/O substrate for xmon commands and for the disassembler in `ppc-dis.c`.
- Its public functions are exposed through `nonstdio.h`.

## Risks
- Uses static global buffers and state, so it is not reentrant.
- `xmon_printf()`’s fallback to `pr_cont()` is deliberately unsafe in debugger contexts if no udbg hooks exist.
- `xmon_write()` assumes `udbg_write()` is callable; if absent, output silently collapses to the fallback path only for formatted printing.
- The 256-byte line buffer and 1024-byte output buffer truncate oversized input/output.

## Test/build signals
- Build signal is linkage against `udbg` helpers and xmon consumers.
- Runtime signals are interactive:
  - pagination prompt text appears when enabled
  - line editing echoes backspace/Ctrl-U behavior
  - missing udbg hooks trigger the printk fallback path
