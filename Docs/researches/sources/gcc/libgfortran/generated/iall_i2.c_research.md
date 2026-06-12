# Research: sources/gcc/libgfortran/generated/iall_i2.c

## Purpose
Provides the `INTEGER(2)` specialization of the `IALL` intrinsic, reducing one array dimension via bitwise AND. It supports unmasked execution, logical-array masks, and scalar logical masks.

## Important APIs/Data Structures
- `iall_i2`, `miall_i2`, `siall_i2`.
- `gfc_array_i2` as both source and destination descriptor type.
- `gfc_array_l1` for masks and `index_type`-based stride/extent counters for traversal.
- Descriptor helpers from `libgfortran.h`, especially allocation, rank/extent queries, and bounds checking.

## Control Flow
The main routine computes the reduced-rank result layout by removing the chosen dimension from the source descriptor, allocates or validates the destination descriptor, and traverses all remaining coordinates with `count[]`. Within each slice it initializes the accumulator to all ones in `GFC_INTEGER_2`, ANDs each element along the reduced dimension into it, and writes the result. If the reduced extent is nonpositive, it stores `0`.

`miall_i2` adds mask normalization and only reduces masked-in elements while also validating mask extents under bounds checking. `siall_i2` either calls the unmasked routine or explicitly fills the shaped destination array with zeros when the scalar mask is false.

## Dependencies
Depends on `libgfortran.h` and `HAVE_GFC_INTEGER_2`. All runtime services are shared with the rest of libgfortran rather than being implemented locally.

## Integration Points
This file is one leaf in the integer reduction intrinsic ABI. Lowered Fortran code reaches it for `IALL` over `INTEGER(2)` arrays with a `DIM` argument.

## Risks
The masked semantics depend on the AND identity value and whether masked-out slices are expected to collapse to zero or all ones; understanding the higher-level intrinsic contract matters here. The generated source also contains template leftovers around `HAVE_BACK_ARG`, suggesting there is risk if unusual preprocessor settings are used.

## Test/Build Signals
Compilation is gated by `#if defined (HAVE_GFC_INTEGER_2) && defined (HAVE_GFC_INTEGER_2)`. Exported symbols, result bounds checks, and mask/source extent checks are the main internal validation signals.
