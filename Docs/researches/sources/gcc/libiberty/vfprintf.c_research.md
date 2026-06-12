# Research: sources/gcc/libiberty/vfprintf.c

## Purpose
Implements `vfprintf` in terms of the traditional `_doprnt` backend for older stdio environments that expose `_doprnt` but not the ISO `vfprintf`.

## Important APIs/Data Structures
Sole API: `int vfprintf (FILE *stream, const char *format, va_list ap)`.

## Control Flow
After `#undef vfprintf`, the function forwards directly to `_doprnt(format, ap, stream)` and returns that result.

## Dependencies
Includes `ansidecl.h`, `stdarg.h`, and `stdio.h`, then depends on the nonstandard `_doprnt` symbol supplied by the host C library.

## Integration Points
This file is the low-level fallback target used by the `vprintf.c` wrapper and conceptually by `vsprintf.c` in similar environments.

## Risks
`_doprnt` is nonstandard and host-specific, so portability depends on old stdio internals that modern systems may not expose. Formatting fidelity is only as good as the host `_doprnt`.

## Test/Build Signals
There is no local test block. Its usefulness is inferred from the companion wrappers `vprintf.c` and `vsprintf.c`.
