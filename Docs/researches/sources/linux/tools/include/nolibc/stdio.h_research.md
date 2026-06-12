# Research: sources/linux/tools/include/nolibc/stdio.h

## Purpose

`stdio.h` implements nolibc's minimal file and formatted I/O layer on top of file descriptors and `read()`/`write()` syscalls.

## Important APIs and Data Structures

Important data structures and APIs include dummy `FILE`, encoded `stdin`/`stdout`/`stderr`, `fdopen()`, `fopen()`, `fileno()`, `fflush()`, `fclose()`, character I/O, `fread()`, `fwrite()`, `fgets()`, `fputs()`, `puts()`, `fseek()`, printf-family helpers, scan/conversion helpers, and `strerror()`.

## Control Flow

Stream pointers encode the underlying descriptor as bitwise-not of the fd. Open helpers translate modes to flags and call `open()`. Read/write helpers loop until the requested byte count is satisfied or a syscall fails. Formatting routes through a callback-based printf engine so `printf`, `fprintf`, `snprintf`, and related functions share conversion logic.

## Dependencies

The header includes `std.h`, `arch.h`, `errno.h`, `fcntl.h`, `types.h`, `sys.h`, `stdarg.h`, `stdlib.h`, `string.h`, and `compiler.h`.

## Integration Points

It is included by `nolibc.h`, used by `err.h` and `getopt.h` diagnostics, and provides the user-facing I/O layer for nolibc programs without buffering or heap-backed stream state.

## Risks

The `FILE *` encoding is intentionally incompatible with real libc streams and catches positive pointer misuse as `EBADF`. Formatting coverage is smaller than full libc, buffering modes are mostly no-ops, and pointer arithmetic on `void *` relies on compiler extensions used elsewhere in nolibc.

## Test and Build Signals

Signals include read/write short-count tests, invalid stream tests, mode parsing for `fopen()`, printf and snprintf conversion tests, `strerror()` coverage, and static nolibc builds without libc stdio symbols.
