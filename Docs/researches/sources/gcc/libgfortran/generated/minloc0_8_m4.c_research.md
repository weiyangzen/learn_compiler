# Research: sources/gcc/libgfortran/generated/minloc0_8_m4.c

## Purpose
- This generated file implements full-array `MINLOC` for `UNSIGNED(4)` arrays and returns one-based coordinates as `INTEGER(8)`.
- It provides `minloc0_8_m4`, `mminloc0_8_m4`, and `sminloc0_8_m4`.

## Important APIs/Data Structures
- `gfc_array_m4 *array` describes `GFC_UINTEGER_4` source storage.
- `gfc_array_i8 *retarray` is the rank-1 coordinate vector returned to the caller.
- `GFC_DESCRIPTOR_*` metadata plus `count[]`, `extent[]`, `sstride[]`, and `mstride[]` implement the flattened iteration logic.
- `gfc_array_l1 *mask` is normalized to bytewise logical access in the masked path.

## Control Flow
- Common setup validates rank, allocates or checks the destination descriptor, and handles empty extents with zero output.
- `minloc0_8_m4` seeds `minval` from the type-specific huge sentinel and updates coordinates whenever a smaller value is found; `back` determines tie overwrite behavior.
- `mminloc0_8_m4` adds element-wise masking and preserves the zero vector if the mask rejects every element.
- `sminloc0_8_m4` handles scalar mask semantics directly.

## Dependencies
- `libgfortran.h` provides descriptors, allocation, runtime errors, logical mask conversion, and export annotations.
- `<assert.h>` is included by the generator template.
- The file builds only with `HAVE_GFC_UINTEGER_4 && HAVE_GFC_INTEGER_8`.

## Integration Points
- Lowered `MINLOC` over `UNSIGNED(4)` arrays with 8-byte integer results targets these symbols.
- The result descriptor ABI matches other libgfortran reductions, including internal allocation and optional bounds checks.
- This specialization shares a generator template with the signed and real `minloc0_8_*` files.

## Risks
- The array-masked numeric `BACK` loop again appears to leave mask progression implicit while advancing the data pointer, which is the main correctness concern.
- The code assumes descriptor-reported strides are sufficient to traverse exotic array sections correctly.
- Template-wide regressions can affect this path even when the local diff looks type-only.

## Test/Build Signals
- `export_proto` marks the three entry points as runtime-visible.
- Strong coverage should combine masks, empty extents, equal minima, and non-contiguous descriptors.
- Because `UNSIGNED(4)` is more common than some wide kinds, this file can help expose family-wide numeric template issues.
