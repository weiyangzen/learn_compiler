# Research: sources/gcc/libgfortran/m4/findloc1.m4

## Purpose
`findloc1.m4` sets up reduced-rank `FINDLOC` generation for non-character element types when a `DIM` argument is present. It supplies signatures and comparison semantics to the shared `ifindloc1.m4` engine.

## Important APIs/data structures
- Defines headers for:
  - `findloc1_<atype_code>`
  - `mfindloc1_<atype_code>`
  - `sfindloc1_<atype_code>`
- The generated routines return an index array with rank one less than the input.
- `comparison` is `*src == value`; `len_arg` is empty; `base_mult` is `1`.

## Control flow
- This file only declares the parameterization.
- `ifindloc1.m4` emits the runtime algorithm that validates `DIM`, allocates the reduced-rank result, and searches each slice along that dimension.

## Dependencies
- Includes `iparm.m4` and `ifindloc1.m4`.
- Generated code relies on `libgfortran.h` descriptor and bounds helpers.

## Integration points
- Specializes the shared reduced-rank `FINDLOC` implementation for scalar-comparable non-string types.
- Must stay aligned with caller expectations for the `DIM` and optional mask arguments.

## Risks
- Almost all behavior is inherited from `ifindloc1.m4`, so local edits can be deceptively high impact.
- Reduced-rank result shape is sensitive to descriptor conventions and can regress without obvious compile failures.

## Test/build signals
- Validation should emphasize `DIM` bounds checking and empty-extent behavior after generation.
- Build success confirms that the generated symbol family is consistent with declarations elsewhere.
