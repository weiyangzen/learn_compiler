# Research: sources/gcc/libssp/memset-chk.c

## Purpose
Provides `__memset_chk`, the checked backend for fortified `memset` calls.

## Important APIs/data structures
- `void *__memset_chk(void *dest, int val, size_t len, size_t slen)`.
- `len` is the requested fill size and `slen` is the destination object bound.
- Uses libc `memset` and `__chk_fail()`.

## Control flow
The wrapper compares `len` to `slen`, aborts when the request exceeds the bound, and otherwise delegates to `memset(dest, val, len)`.

## Dependencies
Requires `config.h`, `<ssp/ssp.h>`, `<string.h>`, and the failure routine defined in `ssp.c`.

## Integration points
`ssp/string.h` routes fortified `memset` and `bzero` expansions through `__builtin___memset_chk`, so this symbol underpins both standard and BSD-style zeroing paths in the shim headers.

## Risks
Only object size is checked. Miscomputed bounds or destination aliases can still produce false confidence, and the wrapper intentionally does nothing for semantic issues such as invalid pointers.

## Test/build signals
The file should compile unconditionally when headers are present. Runtime checks are simple: bounded fills succeed and oversized requests terminate through the shared fail path.
