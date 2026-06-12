# Research: sources/gcc/libgfortran/generated/minloc0_4_i16.c

## Purpose
This source implements the generated whole-array `MINLOC` runtime for `INTEGER(16)` inputs with `INTEGER(4)` result coordinates. It exports `minloc0_4_i16`, `mminloc0_4_i16`, and `sminloc0_4_i16`.

## Important APIs/Data Structures
- `gfc_array_i16` is the source descriptor and `gfc_array_i4` is the destination descriptor.
- The result vector has one 4-byte coordinate per source dimension.
- `back` selects first-match or last-match behavior for equal minima.
- Descriptor-driven traversal uses `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride`.

## Control Flow
The unmasked routine rejects rank-zero arrays, allocates or checks the rank-length result vector, returns zeros for empty extents, initializes coordinates to one, and then scans the full source array for the minimum. The masked routine adds logical-mask normalization and extent checking, keeps the destination zeroed until a masked element qualifies, and writes one-based coordinates only for selected elements. The scalar-mask helper delegates on true and returns zeros on false.

## Dependencies
Dependencies are `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Build support requires `HAVE_GFC_INTEGER_16 && HAVE_GFC_INTEGER_4`.

## Integration Points
These entry points are runtime targets for lowered `MINLOC` over 16-byte integer arrays when the result kind is 4. They use the same descriptor ABI and deferred-allocation behavior as the rest of libgfortran.

## Risks
The result kind is narrower than the source kind and could overflow if a caller ever constructs a shape whose coordinate exceeds `INTEGER(4)` range. `back` changes equal-minimum behavior, and all-false masks intentionally produce zero coordinates. The wide input kind also makes target coverage less common.

## Test/Build Signals
Compilation should be conditional on both kind macros. Strong tests include repeated minima with each `back` setting, empty extents, all-false masks, preallocated outputs under bounds checking, and platforms where 16-byte source integers are available.
