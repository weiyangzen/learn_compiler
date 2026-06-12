# Research: sources/gcc/libgfortran/generated/maxloc0_16_s4.c

## Purpose
Implements libgfortran's MAXLOC specialization for `CHARACTER(kind=4)` arrays, returning the location vector in `INTEGER(16)` storage. The file exports unmasked, array-masked, and scalar-masked entrypoints for the rank-preserving MAXLOC form that returns one subscript per source dimension.

## Important APIs/Data Structures
- Entry points: `maxloc0_16_s4`, `mmaxloc0_16_s4`, `smaxloc0_16_s4`.
- Descriptors: `gfc_array_s4` input, `gfc_array_i16` result, `gfc_array_l1` array mask.
- Character comparison helper: `compare_fcn(const GFC_UINTEGER_4 *, const GFC_UINTEGER_4 *, gfc_charlen_type)` using `memcmp` or `memcmp_char4`.
- Descriptor/runtime helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Traversal state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, and `maxval` as a pointer to the best character element.

## Control Flow
- Validates positive rank, allocates the result vector on demand, and returns zeros immediately if any extent is non-positive.
- Multiplies every source stride by `len`, because each logical array element spans `len` character storage units.
- Initializes the unmasked result to ones and updates it whenever `compare_fcn` finds a lexicographically larger element, or an equal element when `back` is true.
- `mmaxloc0_16_s4` defers to the unmasked function when `mask == NULL`; otherwise it normalizes the logical mask to `LOGICAL(1)`, initializes the result to zeros, and only considers elements with `*mbase != 0`.
- `smaxloc0_16_s4` bypasses scanning when a scalar mask is false and writes an all-zero location vector instead.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_UINTEGER_4) && defined(HAVE_GFC_INTEGER_16)`.
- Depends on `libgfortran.h` plus `stdlib.h`, `string.h`, and `limits.h` for allocation and bytewise character comparison support.
- Uses the template-defined `HAVE_BACK_ARG` path so all exported entrypoints accept the `back` tie-break argument.

## Integration Points
- `export_proto` publishes the symbol trio for libgfortran's CHARACTER(4) MAXLOC lowering.
- Relies on the standard libgfortran array descriptor ABI, including rank/extent metadata and byte-addressable mask strides.
- Shares the common MAXLOC contract that empty inputs or fully false masks yield zero subscripts.

## Risks
- Character ordering is raw storage ordering through `memcmp` or `memcmp_char4`, so semantics depend on correct element width and `len`.
- Manual multidimensional pointer rollback is duplicated template code and is sensitive to descriptor corruption.
- Bounds and mask-shape checks only run when runtime bounds checking is enabled.

## Test/Build Signals
- No dedicated tests or build rules appear in the file itself.
- Build inclusion is signaled by the `HAVE_GFC_*` guard pair and the exported symbol definitions.
- Runtime self-checks are limited to rank validation, optional bounds/mask extent checks, and explicit zero-result handling for empty or fully masked-out scans.
