# Research: sources/gcc/libgfortran/generated/minloc0_8_m16.c

## Purpose
- This file implements generated full-array `MINLOC` support for `UNSIGNED(16)` arrays returning `INTEGER(8)` coordinates.
- It exports `minloc0_8_m16`, `mminloc0_8_m16`, and `sminloc0_8_m16`.

## Important APIs/Data Structures
- `gfc_array_m16 *array` is the input descriptor over `GFC_UINTEGER_16`.
- `gfc_array_i8 *retarray` is a rank-sized coordinate vector of `GFC_INTEGER_8`.
- Descriptor metadata is consumed through `GFC_DESCRIPTOR_*`; loop state lives in `count[]`, `extent[]`, `sstride[]`, and `mstride[]`.
- The masked path converts logical element storage to `GFC_LOGICAL_1` addressing with `GFOR_POINTER_TO_L1`.

## Control Flow
- Each routine validates positive rank, allocates or validates the result descriptor, and returns zeros for empty extents.
- `minloc0_8_m16` performs the unmasked minimum search and uses `back` to decide first-versus-last tie handling.
- `mminloc0_8_m16` filters by an array mask and leaves the destination zeroed when no candidate is accepted.
- `sminloc0_8_m16` is the scalar-mask wrapper around the same reduction semantics.

## Dependencies
- `libgfortran.h` provides descriptor accessors, allocation, runtime errors, mask conversion, and `export_proto`.
- `<assert.h>` is template boilerplate.
- Build emission is guarded by `HAVE_GFC_UINTEGER_16 && HAVE_GFC_INTEGER_8`.

## Integration Points
- Compiler-lowered `MINLOC` over `UNSIGNED(16)` arrays with 8-byte integer results lands on these helpers.
- The descriptor ABI and lazy output allocation match the rest of libgfortran intrinsic runtime.
- This path is the wide-unsigned member of the same generated family as the more common `m1`, `m2`, `m4`, and `m8` variants.

## Risks
- The masked numeric `BACK` inner loop still appears to move data and not mask state, which is the strongest correctness concern in the file.
- Rare wide-unsigned targets may not exercise this specialization often.
- The explicit multidimensional walk is compact but fragile under template regressions.

## Test/Build Signals
- `export_proto` marks all three functions as runtime-visible symbols.
- Good tests should include wide-value ordering, duplicate minima, masked no-hit behavior, and non-unit strides.
- Meaningful validation requires a target that actually defines `GFC_UINTEGER_16` and `INTEGER(8)` runtime kinds.
