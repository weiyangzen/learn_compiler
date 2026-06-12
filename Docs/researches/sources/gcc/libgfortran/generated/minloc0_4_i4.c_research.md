# Research: sources/gcc/libgfortran/generated/minloc0_4_i4.c

## Purpose
This source implements whole-array `MINLOC` for `INTEGER(4)` arrays with `INTEGER(4)` result coordinates. It exports `minloc0_4_i4`, `mminloc0_4_i4`, and `sminloc0_4_i4`.

## Important APIs/Data Structures
- `gfc_array_i4` is used for both the input descriptor and the output coordinate descriptor.
- The output is a rank-length vector of one-based indices.
- `back` changes equal-minimum tie handling.
- Descriptor-based traversal relies on `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride`.

## Control Flow
The unmasked routine allocates or validates the output vector, rejects rank-zero input, returns zeros for empty extents, initializes coordinates to one, and then scans the full array for the minimum value. When `back` is true, equal minima overwrite the current coordinate vector; otherwise only strict improvements win. The masked path adds logical-mask normalization and extent checking, updates only on true mask elements, and leaves zero coordinates for an all-false mask. The scalar-mask wrapper either delegates or returns the zero vector.

## Dependencies
Dependencies are `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Build support is gated by `HAVE_GFC_INTEGER_4`.

## Integration Points
These entry points are standard libgfortran runtime hooks for lowered `MINLOC` over ordinary 4-byte integers when the result kind is also 4. Their behavior matches the surrounding generated intrinsic helpers.

## Risks
This is the most common integer variant, so subtle tie-breaking regressions would be widely visible. All-false masks returning zeros is correct but differs from the unmasked one-based initialization. Noncontiguous descriptor traversal is entirely stride-driven, so caller metadata errors will corrupt the result silently when bounds checks are off.

## Test/Build Signals
The file should compile anywhere `HAVE_GFC_INTEGER_4` is enabled. Good tests cover repeated minima with both `back` modes, empty extents, all-false masks, noncontiguous descriptors, and preallocated result bounds checking.
