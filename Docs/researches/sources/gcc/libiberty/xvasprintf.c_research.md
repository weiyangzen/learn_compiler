# Research: sources/gcc/libiberty/xvasprintf.c

## Purpose
Implements a fail-fast `vasprintf` analogue that guarantees a returned heap string or terminates the process.

## Important APIs/Data Structures
Public API: `char *xvasprintf (const char *format, va_list args)`. It shares the `libiberty_vprintf_buffer_size` estimator with `vasprintf.c`.

## Control Flow
The function computes the estimated buffer size, allocates that many bytes with `xmalloc`, formats into the buffer with `vsprintf`, and returns the string. The signature has a FreeBSD `_BSD_VA_LIST_` compatibility branch just like `vasprintf.c`.

## Dependencies
Includes `config.h`, `ansidecl.h`, `stdarg.h`, optional `string.h`, `libiberty.h`, and `vprintf-support.h`.

## Integration Points
This file is the allocation-policy variant used by `xasprintf.c` and any code that prefers non-recoverable formatting allocation failures.

## Risks
Safety depends on the estimator never underestimating because the final write uses unbounded `vsprintf`. Allocation failure is fatal rather than reportable. Like the non-x variant, formatting semantics are inherited from the host `vsprintf`.

## Test/Build Signals
There is no stand-alone test block here, but the code path shares estimator logic with `vasprintf.c` and is indirectly validated by that file's test mode.
