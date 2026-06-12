# Research: sources/gcc/libgfortran/generated/findloc1_i8.c

## Purpose
Implements the `INTEGER(8)` specialization of libgfortran's rank-reducing `FINDLOC` intrinsic. The code searches along one axis of an array and emits a reduced-rank array of 1-based match positions.

## Important APIs/Data Structures
- `findloc1_i8`, `mfindloc1_i8`, `sfindloc1_i8`.
- `gfc_array_i8` for the searched array, `gfc_array_l1` for logical masks, and `gfc_array_index_type` for the output.
- Descriptor utilities and runtime helpers from `libgfortran.h`, including shape setup and bounds checking.

## Control Flow
The unmasked function validates the requested dimension, computes the length and stride of that axis, and derives reduced-dimension extents/strides for all remaining axes. It allocates the return array if needed, then iterates slice-by-slice with a multidimensional counter. For each slice it performs a forward or backward linear search for `value` and writes the 1-based position or `0`.

The masked function keeps an aligned logical-mask cursor in addition to the data cursor and only accepts masked-in matches. The scalar-mask function either delegates to the unmasked function or, when the mask is false, shapes the destination and fills it with zeros without reading the source array.

## Dependencies
Relies on `libgfortran.h`, `<assert.h>`, and `HAVE_GFC_INTEGER_8`. Mask handling depends on `GFOR_POINTER_TO_L1` and byte-stride metadata from the generic logical descriptor.

## Integration Points
This symbol set is part of libgfortran's generated intrinsic support for different element kinds. It plugs into front-end lowering for `INTEGER(8)` `FINDLOC` calls and shares the descriptor ABI with the rest of the runtime library.

## Risks
Large-stride or noncontiguous descriptors are supported purely through arithmetic, so correctness depends on callers providing valid descriptors. Because the algorithm is a linear scan per slice, performance scales directly with the reduced dimension's extent. Generated duplication also raises the chance of family-wide maintenance bugs.

## Test/Build Signals
The compile-time feature guard is `HAVE_GFC_INTEGER_8`. Runtime validation hooks for rank/extent mismatches are present behind `compile_options.bounds_check`, and the three exported entry points make this file visible in the intrinsic ABI.
