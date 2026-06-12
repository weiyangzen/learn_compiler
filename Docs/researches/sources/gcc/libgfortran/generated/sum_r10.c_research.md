# Research: sources/gcc/libgfortran/generated/sum_r10.c

## Purpose
Implements the libgfortran specialization of `SUM` for `REAL(10)` arrays, represented here by `gfc_array_r10` / `GFC_REAL_10`. It exposes `sum_r10`, `msum_r10`, and `ssum_r10` for the plain and masked variants.

## Important APIs/Data Structures
- Core runtime types are `gfc_array_r10`, `GFC_REAL_10`, `gfc_array_l1`, and `index_type`.
- Descriptor logic is handled with `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`.
- Runtime support uses `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `compile_options.bounds_check`, and `export_proto`.
- Generic multidimensional traversal is implemented with `count`, `extent`, `sstride`, `dstride`, and `mstride`.

## Control Flow
- `sum_r10` validates the reduction dimension, derives the return descriptor of rank `source_rank - 1`, allocates storage when needed, and accumulates one slice per output element.
- `msum_r10` falls back to `sum_r10` on a null mask; otherwise it byte-normalizes the logical mask and includes only masked-in elements in the reduction.
- `ssum_r10` reuses `sum_r10` for null/true scalar masks and otherwise emits a zero-filled result array with the same post-reduction shape.

## Dependencies
- Depends on `libgfortran.h` for runtime descriptors, allocation helpers, mask conversion, and error reporting.
- The generated compile gate is `#if defined (HAVE_GFC_REAL_10) && defined (HAVE_GFC_REAL_10)`.
- `HAVE_BACK_ARG` changes the generated plain-sum loop/call variant.

## Integration Points
- Used by the frontend lowering of `SUM` on `REAL(10)` arrays.
- Tied to the standard libgfortran descriptor ABI and bounds-check mode.
- The three entry points let the frontend choose the cheapest runtime path based on whether the mask is absent, scalar, or array-valued.

## Risks
- Accumulation stays in `GFC_REAL_10`, so precision loss, NaN propagation, and rounding follow the target long-real representation.
- Valid descriptor metadata is assumed throughout the generic stride math.
- Any mismatch between generated `HAVE_BACK_ARG` expectations and external declarations would be fragile.

## Test/Build Signals
- Generated runtime source with no embedded tests.
- Buildability depends on `HAVE_GFC_REAL_10` support and the libgfortran runtime layer.
- Explicit error paths exist for invalid dimensions, wrong return rank, unsupported logical kinds, and bounds-check failures.
