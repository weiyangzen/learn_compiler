# Research: sources/gcc/libgfortran/m4/findloc0.m4

## Purpose
`findloc0.m4` parameterizes generation of rank-preserving `FINDLOC` implementations for non-character element types. It defines the exported signatures and comparison expression, then delegates the actual algorithm to `ifindloc0.m4`.

## Important APIs/data structures
- Defines `header1`, `header2`, and `header3` for plain, masked, and scalar-mask variants:
  - `findloc0_<atype_code>`
  - `mfindloc0_<atype_code>`
  - `sfindloc0_<atype_code>`
- Defines `comparison` as `*base == value`.
- Sets `len_arg` empty and `base_mult` to `1`.

## Control flow
- The file itself only performs M4 setup.
- After its macro definitions, it includes `ifindloc0.m4`, which emits the actual descriptor traversal code using these parameters.

## Dependencies
- Includes `iparm.m4` and depends on `ifindloc0.m4`.
- Generated C depends on `libgfortran.h` through the included template.

## Integration points
- Specializes the shared `FINDLOC` rank-preserving template for scalar-comparable, non-string element types.
- Symbol names and argument lists must align with callers and declarations elsewhere in the runtime.

## Risks
- The semantics are mostly hidden in `ifindloc0.m4`; incorrect macro definitions here would generate valid but wrong search routines.
- Any signature drift between this file and callers would show up only after M4 expansion/compile.

## Test/build signals
- The template is small because the behavioral validation happens through generated `FINDLOC` tests for numeric/logical types.
- Successful expansion depends on `iparm.m4` supplying the expected type variables.
