# Research: sources/gcc/libgfortran/generated/pack_c10.c

## Purpose
`pack_c10` is the generated `COMPLEX(10)` implementation of the array-mask form of the Fortran `PACK` intrinsic. It gathers elements from a descriptor-backed source array into a rank-one result in array-element order and optionally fills any remaining slots from a caller-provided `VECTOR` argument of the same kind.

## Important APIs/Data Structures
- `pack_c10(gfc_array_c10 *ret, const gfc_array_c10 *array, const gfc_array_l1 *mask, const gfc_array_c10 *vector)` is the specialization entry point.
- `gfc_array_c10` descriptors hold the source, destination, and optional vector metadata, while `GFC_COMPLEX_10` is the concrete element type copied through the gather loop.
- `count`, `extent`, `sstride`, and `mstride` implement the generic multidimensional walk over `ARRAY` and `MASK` in lockstep.
- `GFC_DESCRIPTOR_SIZE(mask)` plus `GFOR_POINTER_TO_L1` normalize logical kinds 1, 2, 4, 8, and optionally 16 into one byte-addressable mask view.
- `count_0`, `xmallocarray`, `runtime_error`, and `compile_options.bounds_check` drive result sizing, allocation, and validation.

## Control Flow
The function first inspects the source rank, captures array and mask strides for every dimension, and normalizes the mask pointer so one traversal loop can handle every supported logical kind. If any source extent is non-positive it treats the array as zero-sized by nulling `sptr`, but it still computes the result extent from `VECTOR` or from `count_0(mask)` when allocation or bounds checking requires it. Once the rank-one result descriptor is allocated or validated, the main loop walks the source and mask together, appends each `COMPLEX(10)` element whose mask slot is true, and then uses the multidimensional counter reset logic to move across the next source element in array order. If `VECTOR` is present and longer than the number of packed elements, a final linear copy appends the unused tail of `VECTOR` into the result.

## Dependencies
This file includes `libgfortran.h` for descriptor operations, allocation helpers, logical-pointer normalization, and runtime diagnostics; it also includes `<string.h>` through the generated template even though the body is copy-oriented rather than string-oriented. The implementation depends on `count_0(mask)` from the runtime reduction helpers and on the exact `gfc_array_c10` descriptor layout generated for `COMPLEX(10)` values.

## Integration Points
The Fortran front end can route descriptor-based `COMPLEX(10)` `PACK` calls to `pack_c10` when the result cannot be resolved statically. This specialization integrates with libgfortran's shared descriptor ABI for assumed-shape arrays, with the logical-mask runtime conventions used across transformational intrinsics, and with any caller that passes a preallocated result while bounds checking is active.

## Risks
This function assumes the caller has already honored the Fortran conformability rules between `ARRAY`, `MASK`, and `VECTOR`; it validates the result extent, but it does not independently prove that the mask shape matches the data shape. Unsupported logical storage sizes raise `runtime_error`, and corrupted strides would misaddress memory because the traversal loop trusts descriptor metadata. Zero-sized arrays also bypass the gather loop entirely, so bugs around mask contents can be hidden when the shape collapses to zero.

## Test/Build Signals
The specialization only appears when `HAVE_GFC_GFC_COMPLEX_10` is defined for this kind. Bounds-check builds exercise the `ret` extent verification path, unusual logical kinds exercise the `GFOR_POINTER_TO_L1` conversion path, and regression tests that use `VECTOR` longer than the number of selected elements are the clearest signal that the tail-fill logic still matches the Fortran `PACK` contract.
