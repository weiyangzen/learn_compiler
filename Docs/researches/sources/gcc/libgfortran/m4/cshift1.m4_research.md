# Research: sources/gcc/libgfortran/m4/cshift1.m4

## Purpose
`cshift1.m4` generates the main `CSHIFT` implementation for array-valued shift arguments and character arrays. It performs descriptor validation and dispatches to typed helpers where possible.

## Important APIs/data structures
- Generates a generic internal `cshift1(...)` for `gfc_array_char` plus exported wrappers such as `cshift1_<atype_kind>`, `_char`, and `_char4`.
- Uses `size0`, `bounds_equal_extents`, `bounds_reduced_extents`, `GFC_DTYPE_TYPE_SIZE`, and many `GFC_DESCRIPTOR_*` macros.
- Dispatch table branches to typed helpers like `cshift1_<atype_kind>_i4`, `_r8`, `_c16`, etc.

## Control flow
- The generic path validates `DIM`, allocates the return descriptor if needed, and checks extents under bounds-check mode.
- For non-character storage classes it inspects `GFC_DTYPE_TYPE_SIZE(array)` and tail-calls a pre-generated typed helper.
- If helper dispatch is not used, the generic code computes section traversal metadata, reads one shift value per section, normalizes it, and copies data with block or scalar moves.
- Separate wrappers preserve Fortran character-length calling conventions for byte and char4 character kinds.

## Dependencies
- Includes `libgfortran.h`, `string.h`, and `iparm.m4`.
- Relies on helper functions declared in `libgfortran.h`, including the `cshift1_*_<element>` family generated elsewhere.

## Integration points
- Serves as the frontend for `CSHIFT` when the shift operand is an array rather than a scalar.
- Character-specialized wrappers integrate Fortran hidden-length argument conventions with the generic descriptor runtime.

## Risks
- The large manual dispatch table must stay synchronized with dtype tags and generated helper availability in the rest of the runtime.
- Bounds and allocation logic live in the frontend, while data motion lives in helpers; bugs can arise at the split boundary.
- Character and char4 wrapper paths add ABI sensitivity because they carry ignored length arguments for compatibility.

## Test/build signals
- Multiple `#if defined(HAVE_...)` guards show that emitted dispatch cases vary by target scalar support.
- Build success should confirm that every referenced typed helper prototype exists for the active configuration.
