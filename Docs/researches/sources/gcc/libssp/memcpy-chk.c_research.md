# Research: sources/gcc/libssp/memcpy-chk.c

## Purpose
Provides `__memcpy_chk`, the checked runtime backend for fortified `memcpy` calls emitted by GCC when destination object size is available.

## Important APIs/data structures
- `void *__memcpy_chk(void *dest, const void *src, size_t len, size_t slen)`.
- `len` is the requested copy length and `slen` is the compiler-supplied destination capacity.
- Uses libc `memcpy` and the shared abort routine `__chk_fail()`.

## Control flow
The function is deliberately minimal: compare `len` against `slen`, abort on `len > slen`, otherwise tail into `memcpy(dest, src, len)` and return libc's result.

## Dependencies
Requires `config.h`, `<ssp/ssp.h>`, `<string.h>` when present, and the fail implementation from `ssp.c`.

## Integration points
`ssp/string.h` maps fortified `memcpy` invocations to `__builtin___memcpy_chk`, which ultimately resolves to this symbol in libssp when the libc does not provide its own implementation. Other checked wrappers follow the same signature pattern, making this file a model for the simplest fortify adapter.

## Risks
The check only reasons about destination size; it does not address overlap, source validity, or whether the compiler computed the true object bound. Any mismatch between `slen` and the real destination object turns this into either a false abort or an undetected copy.

## Test/build signals
Expected runtime signals are normal copies when `len <= slen` and immediate termination through `__chk_fail()` when `len` exceeds the known bound. There are no local build conditionals, so compilation mostly validates header availability and symbol resolution.
