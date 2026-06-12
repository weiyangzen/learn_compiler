# Research: sources/gcc/libgfortran/generated/findloc1_r10.c

## Purpose
Implements `FINDLOC` for `REAL(10)` arrays with a `DIM` argument, including masked and scalar-mask variants. It is the extended-precision floating-point specialization of the generated `findloc1_*` family.

## Important APIs/Data Structures
- `findloc1_r10`, `mfindloc1_r10`, `sfindloc1_r10`.
- `gfc_array_r10` as the source descriptor and `gfc_array_index_type` as the destination descriptor.
- `gfc_array_l1` for array masks.
- Common runtime helpers/macros from `libgfortran.h`, plus `<assert.h>`.

## Control Flow
The file follows the standard generated pattern: validate `DIM`, extract the searched-axis length and stride, fold all remaining axes into reduced-rank traversal metadata, allocate or validate the result descriptor, and loop over all slices. Each slice is scanned linearly, either front-to-back or back-to-front, and equality is tested with `*src == value`. The stored result is the first matching 1-based position, or `0` if no element matches.

`mfindloc1_r10` adds logical-array masking by normalizing the mask to 1-byte logical accesses and advancing it with byte strides parallel to the data walk. `sfindloc1_r10` uses the plain path when the scalar mask is true; otherwise it allocates/validates the result and zero-fills it.

## Dependencies
Depends on `libgfortran.h`, `<assert.h>`, and `HAVE_GFC_REAL_10`. It uses generic descriptor machinery and runtime diagnostics supplied by the library rather than any kind-specific support code.

## Integration Points
This specialization serves front-end generated `FINDLOC` calls on `REAL(10)` arrays. It shares the same ABI and descriptor conventions as the integer and string versions, differing mainly in element type and comparison expression.

## Risks
The search uses exact floating-point equality, which is often surprising for real-valued Fortran code and may produce no match for values affected by rounding. Availability also depends on `REAL(10)` support on the target. Otherwise, the same descriptor-shape and stride risks as the other generated variants apply.

## Test/Build Signals
`#if defined (HAVE_GFC_REAL_10)` is the key build gate. The file exports three runtime symbols and contains bounds-check branches that exercise descriptor validation paths when enabled.
