# Research: sources/gcc/libgfortran/m4/ifindloc1.m4

## Purpose
`ifindloc1.m4` is the shared implementation template for reduced-rank `FINDLOC` with a `DIM` argument. It emits slice-wise searches that return one index per section orthogonal to the searched dimension.

## Important APIs/data structures
- Consumes the same wrapper-supplied macros as `ifindloc0.m4`, adapted to `DIM`-based signatures.
- Uses `gfc_array_index_type` result descriptors with rank one less than the source.
- Employs `bounds_ifunction_return`, descriptor stride/extent macros, `xmallocarray`, and logical-mask normalization helpers.

## Control flow
- The plain variant validates `DIM`, computes the searched dimension length and the extents of the remaining axes, allocates or checks the reduced-rank result descriptor, and then iterates section by section.
- For each section it scans along the chosen dimension either forward or backward, writing the first matching 1-based position or zero.
- The masked variant mirrors this with a second pointer stream for the mask slices.
- The scalar-mask variant forwards to the plain implementation when true, otherwise allocates/validates the reduced-rank result and fills it with zeros.

## Dependencies
- Includes `libgfortran.h` and `assert.h`.
- Requires wrapper definitions from files such as `findloc1.m4` and `findloc1s.m4`.

## Integration points
- Implements the runtime core for `FINDLOC(..., DIM=...)` across numeric, logical, and character wrappers.
- The result-descriptor shape conventions must match declarations and callers across the runtime and compiler frontend.

## Risks
- Reduced-rank descriptor construction is easy to get wrong, especially for rank-1 inputs where the output rank becomes zero or one depending on calling convention expectations.
- The masked variant must keep array and mask traversal aligned after removing the searched dimension from the section loops.
- The scalar-mask zero-fill path duplicates some allocation logic, which can drift from the plain path.

## Test/build signals
- Tests should emphasize `DIM` range errors, empty searched dimensions, backward search, and masked slice behavior.
- Build-time correctness depends on wrapper macros defining compatible headers for all three variants.
