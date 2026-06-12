# Research: sources/gcc/libgfortran/generated/iany_i1.c

## Purpose
Implements the `IANY` intrinsic for `INTEGER(1)` arrays, reducing one dimension by bitwise OR. The file supports unmasked execution, full logical-array masking, and scalar logical masking.

## Important APIs/Data Structures
- `iany_i1`, `miany_i1`, `siany_i1`.
- `gfc_array_i1` descriptors for source and destination arrays.
- `gfc_array_l1` for array masks.
- Shared descriptor/runtime infrastructure from `libgfortran.h`, including allocation, bounds checking, and logical normalization.

## Control Flow
`iany_i1` validates the chosen dimension, computes the reduced-axis extent and stride, builds reduced-rank extent/stride tables for all other axes, and allocates or validates the result descriptor. It then traverses each slice and performs a bitwise OR reduction, starting from `0` and OR-ing every element on the reduced dimension into the accumulator. Empty reduced extents also yield `0`.

`miany_i1` uses the same traversal while advancing a normalized logical-array mask in parallel and only OR-ing elements whose mask is true. `siany_i1` delegates to the unmasked form when the scalar mask is true and otherwise shapes and zero-fills the destination result array.

## Dependencies
Depends on `libgfortran.h` and `HAVE_GFC_INTEGER_1`. All shape setup, allocation, diagnostics, and logical-mask handling are delegated to shared runtime helpers.

## Integration Points
This file is one part of libgfortran's integer reduction ABI and is selected for `IANY` over `INTEGER(1)` arrays. It uses the same descriptor calling convention as `IALL` and `FINDLOC`.

## Risks
The generator leaves in `HAVE_BACK_ARG` conditionals and even wrapper calls that appear mismatched to the visible function signatures, making the template pipeline itself a potential maintenance issue. Runtime correctness otherwise depends on descriptor integrity and on the higher-level meaning of OR reduction over fully masked-out slices.

## Test/Build Signals
The compile gate is `#if defined (HAVE_GFC_INTEGER_1) && defined (HAVE_GFC_INTEGER_1)`. The file exports three runtime symbols and includes result-shape plus mask/source extent validation under bounds-check builds.
