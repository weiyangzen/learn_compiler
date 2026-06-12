# Research: sources/gcc/libssp/sprintf-chk.c

## Purpose
Provides `__sprintf_chk`, the fortified `sprintf` backend that preserves the unbounded API shape while enforcing the compiler-known destination size when possible.

## Important APIs/data structures
- `int __sprintf_chk(char *s, int flags, size_t slen, const char *format, ...)`.
- Uses `va_list`, `vsprintf`, `vsnprintf`, and `INT_MAX`.
- Compiled only when `HAVE_USABLE_VSNPRINTF` is available.

## Control flow
The function starts argument collection and chooses between two paths. If `slen` is larger than `INT_MAX`, it falls back to raw `vsprintf`, because `vsnprintf` cannot represent the bound as an `int`. Otherwise it calls `vsnprintf(s, slen, format, arg)` and treats any nonnegative return value greater than or equal to `slen` as overflow, triggering `__chk_fail()`. It always closes the `va_list` and returns the formatting result on success.

## Dependencies
Depends on `config.h`, `<ssp/ssp.h>`, `<stdarg.h>`, `<limits.h>`, `<stdio.h>`, and the shared failure routine in `ssp.c`.

## Integration points
`ssp/stdio.h` maps `sprintf` to `__builtin___sprintf_chk`, which uses this symbol in libssp builds. The file relies on the `configure.ac` `vsnprintf` usability probe to decide whether checked `sprintf` support can exist.

## Risks
The large-bound fallback to `vsprintf` preserves ABI compatibility but removes explicit truncation detection in that edge case. The overflow check depends on standard `vsnprintf` return semantics; nonconforming libc behavior would weaken protection or cause false aborts.

## Test/build signals
Presence of the object file indicates `HAVE_USABLE_VSNPRINTF` was enabled. Runtime tests should cover bounded formatting that fits, bounded formatting that reports truncation and aborts, and very large `slen` values taking the raw `vsprintf` compatibility path.
