# Research: sources/gcc/libssp/mempcpy-chk.c

## Purpose
Implements `__mempcpy_chk`, the fortify wrapper for `mempcpy`, returning a pointer to the byte after the copied region while enforcing the destination bound.

## Important APIs/data structures
- `void *__mempcpy_chk(void *dest, const void *src, size_t len, size_t slen)`.
- Compiled only when `HAVE_MEMPCPY` is set.
- Uses `memcpy` plus pointer arithmetic instead of delegating to libc `mempcpy`.

## Control flow
The wrapper checks `len > slen` and aborts on overflow. On success it performs `memcpy(dest, src, len)` and returns `... + len`, recreating `mempcpy` semantics from universally available primitives.

## Dependencies
Depends on `config.h` for `HAVE_MEMPCPY`, `<ssp/ssp.h>`, `<string.h>`, and `__chk_fail()` from `ssp.c`.

## Integration points
`ssp/string.h` rewrites fortified `mempcpy` calls to `__builtin___mempcpy_chk`, which lands here when libssp provides the symbol. Using `memcpy` internally keeps the implementation independent from whether libc exports `mempcpy` with the exact desired ABI.

## Risks
The file advertises `mempcpy` compatibility only when configure found the function, yet the implementation does not call libc `mempcpy`; this is safe but means probe results govern API exposure more than implementation need. The returned pointer arithmetic assumes byte-addressable `void *` extension behavior from GCC-compatible compilers.

## Test/build signals
Builds should only emit the symbol when `HAVE_MEMPCPY` is defined. Runtime validation should confirm both the overflow abort path and that the return value equals `(char *)dest + len` on successful copies.
