# Research: sources/gcc/libgfortran/generated/in_unpack_c8.c
## Purpose
This file provides `internal_unpack_c8`, the `COMPLEX(8)` specialization for copying packed buffer contents back into descriptor-oriented destination storage.

## Important APIs/data structures
The destination descriptor type is `gfc_array_c8`, the source type is `const GFC_COMPLEX_8 *`, and the code uses `index_type` arrays for counts, extents, and strides. Descriptor access comes from `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, while `memcpy` is used for the contiguous fast path.

## Control flow
The function first handles trivial no-op cases: null source and exact aliasing with `d->base_addr`. It then determines whether the destination layout is contiguous by checking stride progression while computing `dsize`; any non-positive extent returns immediately. If contiguous, it copies the full packed buffer via `memcpy`; otherwise it distributes elements with a multidimensional odometer loop that follows descriptor strides and increments `src` linearly.

## Dependencies
The implementation includes `libgfortran.h` and `<string.h>`, and is compiled only under `HAVE_GFC_COMPLEX_8`. It relies on libgfortran descriptor metadata and libc bulk-copy support.

## Integration points
`internal_unpack_c8` is used after packed temporary processing for `COMPLEX(8)` data, restoring values into caller-visible descriptor storage without changing the descriptor shape itself.

## Risks
The fast-path alias check is intentionally narrow. If descriptor metadata is wrong, the scatter loop will misplace elements with no local safeguards. Empty extents suppress all writes, so callers must already encode the right semantics for zero-sized arrays.

## Test/build signals
No self-tests are present. The main build signal is `HAVE_GFC_COMPLEX_8`, which determines whether this helper is emitted for the current platform.
