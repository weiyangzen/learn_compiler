# Research: sources/gcc/libiberty/vasprintf.c

## Purpose
Implements `vasprintf`, allocating a large-enough buffer for formatted output and returning that heap string to the caller.

## Important APIs/Data Structures
Exported API: `int vasprintf (char **result, const char *format, va_list args)`. Internal helper `int_vasprintf` does the real work. Test-only state includes `global_total_width` under `#ifdef TEST`.

## Control Flow
`int_vasprintf` first asks `libiberty_vprintf_buffer_size` for an estimated upper bound, allocates that many bytes with `malloc`, and then calls `vsprintf` into the allocated buffer. On allocation failure it returns `-1`. The public wrapper exists mainly to smooth over the FreeBSD `_BSD_VA_LIST_` signature variant. A `TEST` block checks that the estimator produces slack rather than exact-or-too-small buffers.

## Dependencies
Includes `config.h`, `ansidecl.h`, `stdarg.h`, optional `string.h`, optional `stdlib.h`, `libiberty.h`, and `vprintf-support.h`. Runtime behavior depends on a working `vsprintf`.

## Integration Points
This function is the backbone for `vsnprintf.c` and the conceptual sibling of `xvasprintf.c`. Callers own the allocated buffer and must `free` it.

## Risks
Correctness depends on `libiberty_vprintf_buffer_size` overestimating every format, because the actual write is done with unbounded `vsprintf`. The implementation assumes that consuming a copied `va_list` in the estimator does not disturb the original `args`, which is valid because the estimator copies it internally. Returned `-1` only signals allocation failure, not formatting failure richness.

## Test/Build Signals
The file contains a `#ifdef TEST` harness that exercises integer, width, precision, string, and floating formatting cases. `vsnprintf.c` depends directly on this implementation.
