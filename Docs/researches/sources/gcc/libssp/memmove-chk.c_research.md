# Research: sources/gcc/libssp/memmove-chk.c

## Purpose
Implements `__memmove_chk`, the checked backend for fortified `memmove` operations where overlap is allowed but destination bounds must still be enforced.

## Important APIs/data structures
- `void *__memmove_chk(void *dest, const void *src, size_t len, size_t slen)`.
- `slen` carries the object-size bound.
- The whole definition is gated by `HAVE_MEMMOVE`.

## Control flow
When `HAVE_MEMMOVE` is defined, the wrapper compares `len` and `slen`, calls `__chk_fail()` on overflow, and otherwise dispatches to libc `memmove`. If the configure probe did not find `memmove`, this translation unit contributes no symbol.

## Dependencies
Depends on configure-generated `HAVE_MEMMOVE`, `<ssp/ssp.h>`, `<string.h>`, and the shared abort path from `ssp.c`.

## Integration points
`ssp/string.h` emits `__builtin___memmove_chk` for fortified calls. Whether this file participates at all is controlled by `configure.ac`, so its existence directly reflects platform probing rather than unconditional library policy.

## Risks
Platforms without `memmove` simply omit the wrapper, which shifts compatibility decisions to configure-time detection. As with `__memcpy_chk`, only destination length is validated; source overlap semantics are left entirely to libc `memmove`.

## Test/build signals
A successful build on capable targets should export `__memmove_chk`; builds on platforms lacking `memmove` should omit it cleanly. Runtime testing should cover both overlapping copies within bounds and abort-on-overflow behavior.
