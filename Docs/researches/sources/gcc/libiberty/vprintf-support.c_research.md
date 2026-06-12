# Research: sources/gcc/libiberty/vprintf-support.c

## Purpose
Estimates an upper bound for the output length of a `vprintf`-style format string so allocation-based wrappers can safely call `vsprintf`.

## Important APIs/Data Structures
Exported API: `int libiberty_vprintf_buffer_size (const char *format, va_list args)`. Important internals are `do_strtoul`, which parses width/precision numbers while preserving `errno` on `_WIN32`, and the local `prec` discriminator that tracks length modifiers such as `l`, `ll`, `z`, and `t`.

## Control Flow
The function begins with `strlen(format) + 1` as a baseline and copies the incoming `va_list` so it can inspect arguments without consuming the original. It then scans the format string: skips flags, parses width and precision (including `*` values from the argument list), consumes length modifiers, adds a conservative constant slack, and advances through the corresponding argument types to keep the copied `va_list` synchronized. Special handling inflates buffers for floating-point exponents and for `%s` lengths by adding `strlen` of the actual argument.

## Dependencies
Includes `config.h`, `ansidecl.h`, `stdarg.h`, `stdio.h`, `errno.h`, optional `string.h`, optional `stdlib.h`, and `libiberty.h`. It uses `strtoul`, `strlen`, `abs`, `va_copy` or a `memcpy` fallback, and standard varargs machinery.

## Integration Points
`vasprintf.c` and `xvasprintf.c` depend on this estimator before calling unbounded `vsprintf`. The header `vprintf-support.h` exposes its single prototype.

## Risks
This is heuristic sizing logic, so underestimation would become a memory corruption bug in downstream `vsprintf` callers. `%s` with a null pointer would crash during `strlen`, mirroring undefined behavior in `printf` but still worth noting. The parser understands a useful subset of length modifiers, yet any missing specifier family must still land in the conservative-overestimate path to remain safe.

## Test/Build Signals
There is no standalone test in this file, but `vasprintf.c` and `vsnprintf.c` both contain `#ifdef TEST` checks that indirectly validate the estimator by ensuring it leaves slack or correct truncation space.
