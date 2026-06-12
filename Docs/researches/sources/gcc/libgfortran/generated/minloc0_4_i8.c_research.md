# Research: sources/gcc/libgfortran/generated/minloc0_4_i8.c

## Purpose
This generated file implements whole-array `MINLOC` for `INTEGER(8)` inputs with `INTEGER(4)` result coordinates. It exports `minloc0_4_i8`, `mminloc0_4_i8`, and `sminloc0_4_i8`.

## Important APIs/Data Structures
- `gfc_array_i8` is the source descriptor and `gfc_array_i4` is the result descriptor.
- The output vector stores one-based coordinates in 4-byte integers, one slot per rank.
- `back` controls whether equal minima can replace the current answer.
- Traversal state is stored in `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride`.

## Control Flow
`minloc0_4_i8` validates rank, allocates or checks the rank-length output vector, returns zeros when any extent is empty, initializes coordinates to one, and scans the entire array while updating the result on winning minima. `mminloc0_4_i8` adds mask extent checks and logical-kind normalization, compares only masked-in elements, and leaves the result zero when the mask selects nothing. `sminloc0_4_i8` delegates to the unmasked implementation for a true scalar mask and otherwise emits zeros.

## Dependencies
It uses `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Build gating is `HAVE_GFC_INTEGER_8 && HAVE_GFC_INTEGER_4`.

## Integration Points
These routines are runtime targets for lowered `MINLOC` on 8-byte integer arrays with result `KIND=4`. They fit into the standard libgfortran descriptor ABI and allocation model.

## Risks
The 4-byte result coordinates are narrower than the 8-byte source kind and could theoretically overflow for very large shapes. Tie handling depends on `back`, and all-false masks intentionally leave zeros. Descriptor stride correctness is essential because there is no contiguous-only specialization.

## Test/Build Signals
Compilation should be conditional on both kind macros. Useful tests include duplicate minima with both `back` values, empty extents, all-false masks, noncontiguous source slices, and preallocated outputs under runtime bounds checking.
