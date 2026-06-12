# Research: sources/gcc/libgfortran/intrinsics/size.c

## Purpose
Supplies legacy runtime implementations of `SIZE` for total element count and single-dimension extent, primarily for old frontend-generated code.

## Important APIs and Data Structures
- `size0(const array_t *array)`: computes the total number of elements.
- `size1(const array_t *array, index_type dim)`: returns the extent of one dimension.
- Descriptor macros provide rank and extents.

## Control Flow
`size0` multiplies extents across all dimensions, clamping negative extents to zero before multiplying. `size1` converts the Fortran dimension argument from 1-based to 0-based indexing, then returns that extent with the same negative-to-zero normalization.

## Dependencies
- `libgfortran.h` for `array_t`, `index_type`, descriptor macros, and export hooks.

## Integration Points
The comments make the file’s role explicit: modern frontend code inlines these operations, but old generated binaries may still depend on the exported symbols. That makes the ABI preservation more important than internal usage.

## Risks
- `size1` does no explicit bounds check on `dim`; correctness assumes callers obey the intrinsic contract.
- Large products can overflow `index_type`, matching historical runtime behavior rather than guarding it.

## Test/Build Signals
The file is intentionally small and compatibility-oriented. Validation should focus on zero-sized dimensions, rank-one and rank-many arrays, and old-code ABI stability rather than new feature behavior.
