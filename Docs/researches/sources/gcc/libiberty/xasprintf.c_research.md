# Research: sources/gcc/libiberty/xasprintf.c

## Purpose
Implements a fail-fast `asprintf`-style API that never returns `NULL`; allocation failures are delegated to the `xmalloc`/`xexit` policy path.

## Important APIs/Data Structures
Public API: `char *xasprintf (const char *fmt, ...)`. It is a small varargs wrapper around `xvasprintf`.

## Control Flow
The function opens a `va_list`, forwards it to `xvasprintf`, closes the list, and returns the allocated string.

## Dependencies
Includes `config.h`, `ansidecl.h`, `libiberty.h`, and `stdarg.h`. Runtime semantics depend entirely on `xvasprintf`.

## Integration Points
This is the convenient variadic front door for callers that want heap formatting with libiberty's fatal-on-OOM behavior.

## Risks
Because failure terminates the process, callers must treat it as an infallible allocation API and cannot recover from OOM locally. Formatting safety still depends on the `xvasprintf` estimator path.

## Test/Build Signals
No local tests are present. The file's relationship to `xvasprintf.c` is the main integration signal.
