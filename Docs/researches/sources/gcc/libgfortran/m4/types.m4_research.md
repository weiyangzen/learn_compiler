# Research: sources/gcc/libgfortran/m4/types.m4

## Purpose
- Provides a minimal set of m4 helpers for mapping filename-derived type codes to libgfortran C type names and array descriptor types.

## Important APIs/Data Structures
- Defines `get_typename2`, `get_typename`, `get_arraytype`, and `name`.
- Maps `i`, `r`, `l`, and `c` code letters to `GFC_INTEGER_*`, `GFC_REAL_*`, `GFC_LOGICAL_*`, and `GFC_COMPLEX_*`.
- Uses the current m4 `file` name to derive the intrinsic basename.

## Control Flow
- All logic is expansion-time string substitution with simple `ifelse` branches.
- No runtime control flow is generated directly by this file.

## Dependencies
- Depends on GNU m4 and the repository’s filename conventions.
- Serves as a lighter-weight alternative to `iparm.m4` for templates that need only basic type mapping.

## Integration Points
- Used by generated-source templates that do not require the richer sentinel and qualifier metadata from `iparm.m4`.
- Contributes to the broader libgfortran code-generation pipeline orchestrated by `regenerate.sh`.

## Risks
- The helper set omits unsigned-type handling present in `iparm.m4`, so using it in the wrong context would misgenerate symbols or types.
- Filename parsing remains convention-dependent and brittle to renames.

## Test/Build Signals
- Successful m4 expansion of templates that include this file is the main signal.
- Build failures would typically appear as unknown type names or malformed symbol names in generated C.
