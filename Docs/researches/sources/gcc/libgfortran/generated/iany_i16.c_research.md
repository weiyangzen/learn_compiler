# Research: sources/gcc/libgfortran/generated/iany_i16.c

## Purpose
Provides the `INTEGER(16)` specialization of the `IANY` intrinsic. It reduces one dimension by bitwise OR and returns a reduced-rank `INTEGER(16)` array.

## Important APIs/Data Structures
- `iany_i16`, `miany_i16`, `siany_i16`.
- `gfc_array_i16` source and result descriptors.
- `gfc_array_l1` for logical-array masks.
- Generic descriptor helpers and runtime support from `libgfortran.h`.

## Control Flow
The unmasked function converts and validates `DIM`, determines the reduced-axis length and stride, and derives the reduced-rank result shape from the remaining axes. After allocating or validating the destination descriptor, it traverses every slice and performs a bitwise OR reduction starting from zero. Each slice result is written directly to the destination array.

The masked path only ORs elements whose logical mask entries are true and validates mask extents when bounds checking is active. The scalar-mask path delegates when the scalar is true and otherwise shapes or validates the destination array before filling it with zeros.

## Dependencies
Requires `libgfortran.h` and `HAVE_GFC_INTEGER_16`. The file uses the runtime's common allocation, bounds-check, and logical normalization helpers.

## Integration Points
This is the wide-integer member of the generated `IANY` family. Front-end lowered `IANY` calls over `INTEGER(16)` arrays rely on these entry points when the target supports that kind.

## Risks
Target support for `INTEGER(16)` is not universal. The source also contains generator artifacts around `HAVE_BACK_ARG` that do not match `IANY` semantics, so unusual preprocessing configurations would be risky. As elsewhere, correctness hinges on descriptor/stride validity.

## Test/Build Signals
Build inclusion is controlled by `#if defined (HAVE_GFC_INTEGER_16) && defined (HAVE_GFC_INTEGER_16)`. Export declarations and bounds-check hooks expose both ABI participation and runtime validation behavior.
