# Research: sources/gcc/libssp/vsnprintf-chk.c

## Purpose
Implements `__vsnprintf_chk`, the checked `va_list` variant behind fortified `vsnprintf`.

## Important APIs/data structures
- `int __vsnprintf_chk(char *s, size_t n, int flags, size_t slen, const char *format, va_list arg)`.
- Uses `va_list` directly instead of constructing one locally.
- Compiled only when `HAVE_USABLE_VSNPRINTF` is set.

## Control flow
The wrapper performs a single precondition check: if the caller requests more writable bytes (`n`) than the destination object size (`slen`), it aborts through `__chk_fail()`. Otherwise it delegates directly to `vsnprintf(s, n, format, arg)` and returns that result. The `flags` parameter is present for ABI compatibility and ignored.

## Dependencies
Depends on `config.h`, `<ssp/ssp.h>`, `<stdarg.h>`, `<stdio.h>`, `HAVE_USABLE_VSNPRINTF`, and the shared fail routine from `ssp.c`.

## Integration points
`ssp/stdio.h` maps fortified `vsnprintf` calls to `__builtin___vsnprintf_chk`, which lands here when libssp supplies the runtime symbol. The file is enabled or disabled by the same configure-time `vsnprintf` behavior probe that controls the formatted-output family.

## Risks
As with `snprintf-chk.c`, protection is only as strong as libc `vsnprintf` once the initial size relation passes. Targets where the configure probe cannot execute may lose this wrapper even if the target libc would be usable.

## Test/build signals
Compilation indicates `HAVE_USABLE_VSNPRINTF` was enabled. Runtime tests should confirm oversized `n` values abort immediately and in-bounds requests behave exactly like libc `vsnprintf`.
