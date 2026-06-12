# Research: sources/gcc/libiberty/vprintf.c

## Purpose
Provides a fallback `vprintf` implemented on top of `vfprintf(stdout, ...)`.

## Important APIs/Data Structures
Sole API: `int vprintf (const char *format, va_list ap)`.

## Control Flow
After undefining any macro form of `vprintf`, the function simply returns `vfprintf(stdout, format, ap)`.

## Dependencies
Includes `ansidecl.h`, `stdarg.h`, and `stdio.h`, and depends on a working `vfprintf` symbol, which in this portability layer may come from `vfprintf.c`.

## Integration Points
This wrapper completes the trio of `vprintf`-family fallbacks documented in the source comment.

## Risks
Behavioral fidelity is inherited entirely from `vfprintf`, including any host-specific `_doprnt` quirks beneath it.

## Test/Build Signals
No local tests are present. The source comment explicitly groups it with the fallback `vfprintf` and `vsprintf` implementations.
