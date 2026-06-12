# Research: sources/gcc/libgfortran/m4/ifindloc2.m4

## Purpose
`ifindloc2.m4` is the shared one-dimensional `FINDLOC` template that returns a scalar index instead of an index vector or reduced-rank array. It supports plain, masked, and scalar-mask searches.

## Important APIs/data structures
- Consumes wrapper-supplied `header1`, `header2`, `header3`, `comparison`, `len_arg`, and `base_mult`.
- Uses rank-1 descriptor access through `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DESCRIPTOR_STRIDE_BYTES`.
- Normalizes logical mask storage with `GFOR_POINTER_TO_L1`.

## Control flow
- The plain implementation checks the array extent, selects forward or reverse traversal based on `back`, and returns the first matching 1-based index or zero.
- The masked implementation performs the same search while consulting the corresponding mask element before evaluating the comparison.
- The scalar-mask wrapper forwards to the plain version when true and otherwise returns zero immediately.

## Dependencies
- Includes `libgfortran.h`.
- Requires a parameterizing wrapper such as `findloc2s.m4` to provide concrete types and comparison semantics.

## Integration points
- Provides the lowest-rank `FINDLOC` building block, especially for character arrays in this subset.
- Shares its public naming conventions with other `FINDLOC` generator families.

## Risks
- The code assumes rank-1 input; misuse through an incorrect caller would not be defended by rich shape checks.
- Mask-kind normalization remains a portability-sensitive point because logical element sizes vary by target.

## Test/build signals
- Runtime tests should cover both search directions, false scalar masks, and multiple logical mask storage sizes.
- Because the template is small, compile success mostly validates signature integration; semantic validation must come from intrinsic tests.
