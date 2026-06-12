# Research: sources/gcc/libssp/strncpy-chk.c

## Purpose
Implements `__strncpy_chk`, the checked backend for fortified `strncpy`.

## Important APIs/data structures
- `char *__strncpy_chk(char *dest, const char *src, size_t len, size_t slen)`.
- Entire definition is conditional on `HAVE_STRNCPY`.
- Uses a single size comparison before delegating to libc `strncpy`.

## Control flow
When the symbol is enabled, the wrapper aborts if the caller requests `len > slen`; otherwise it calls `strncpy(dest, src, len)` and returns the libc result. It does not attempt to reason about source termination because `strncpy` semantics allow partial copies and NUL padding.

## Dependencies
Depends on configure-generated `HAVE_STRNCPY`, `<ssp/ssp.h>`, `<string.h>`, and the fail routine from `ssp.c`.

## Integration points
`configure.ac` either probes for `strncpy` or assumes it in no-link environments, and `ssp/string.h` routes fortified `strncpy` calls to the checked builtin form that can land here.

## Risks
Because `strncpy` semantics are length-driven, the only enforced invariant is that the requested count fits the destination. The file inherits all of `strncpy`'s usual semantic pitfalls, including missing terminators when the source is long.

## Test/build signals
Successful builds on supported targets should export `__strncpy_chk`. Runtime tests should verify pass-through behavior for in-bounds lengths and immediate abort when `len` exceeds `slen`.
