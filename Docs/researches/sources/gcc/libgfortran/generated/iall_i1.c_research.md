# Research: sources/gcc/libgfortran/generated/iall_i1.c

## Purpose
Implements the rank-reducing `IALL` intrinsic for `INTEGER(1)` arrays. For each slice orthogonal to the reduced dimension it computes the bitwise AND of all elements, with support for logical-array masks and scalar logical masks.

## Important APIs/Data Structures
- `iall_i1`, `miall_i1`, `siall_i1`.
- `gfc_array_i1` for both source and destination descriptors, since `IALL` returns the same integer kind as its input.
- `gfc_array_l1` for logical masks.
- Descriptor/runtime helpers from `libgfortran.h`: extent/stride accessors, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.

## Control Flow
`iall_i1` validates the reduced dimension, computes the source length and stride for that axis, derives the reduced-rank extents/strides for all remaining axes, and allocates or validates the destination descriptor. It then iterates over every slice and accumulates a bitwise AND reduction. The identity is initialized to all bits set (`(GFC_INTEGER_1)-1`), but if the reduced dimension has nonpositive extent the stored result is forced to `0`.

`miall_i1` overlays a logical-array mask: only elements with true mask values contribute to the AND, and bounds checking also validates that mask and source extents match. `siall_i1` delegates to the unmasked routine when the scalar mask is true and otherwise still constructs or validates the result array before filling every result element with `0`.

## Dependencies
Depends on `libgfortran.h` and `HAVE_GFC_INTEGER_1`. All allocation, bounds checking, descriptor metadata, and logical-mask normalization come from the shared runtime support layer.

## Integration Points
This file is part of libgfortran's reduction intrinsic ABI for integer kinds. Front-end generated code for `IALL(array, dim=..., mask=...)` over `INTEGER(1)` arrays reaches these symbols through the common descriptor calling convention.

## Risks
The masked path uses an AND identity of all ones even if no masked elements are true, so understanding the surrounding Fortran semantic contract is important when interpreting results. The file also contains dormant `HAVE_BACK_ARG` preprocessor branches inherited from a shared template; within this source they look mismatched to the declared function signatures and would be risky if ever enabled. As with the other generated reducers, stride-heavy traversal logic is dense and descriptor dependent.

## Test/Build Signals
Build inclusion is controlled by `#if defined (HAVE_GFC_INTEGER_1) && defined (HAVE_GFC_INTEGER_1)`. Runtime validation includes both return-array bounds checks and mask/source extent equality checks, and `export_proto` marks the three entry points as ABI-visible.
