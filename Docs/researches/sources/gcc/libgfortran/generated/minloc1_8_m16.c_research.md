# Research: sources/gcc/libgfortran/generated/minloc1_8_m16.c

## Purpose
This generated runtime file handles `MINLOC` for `GFC_UINTEGER_16` source arrays, returning `INTEGER(8)` location values along the reduced dimension. It contains the unmasked path plus array-mask and scalar-mask wrappers.

## Important APIs/data structures
- Exported symbols:
  - `minloc1_8_m16`
  - `mminloc1_8_m16`
  - `sminloc1_8_m16`
- Descriptor types:
  - `gfc_array_m16`, `gfc_array_i8`, `gfc_array_l1`
- Runtime helpers:
  - descriptor rank/extent/stride macros
  - `GFC_DIMENSION_SET`, `xmallocarray`
  - `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`
  - `GFOR_POINTER_TO_L1`

## Control flow
- `minloc1_8_m16` reduces one chosen dimension from the source descriptor, allocating a rank-1-smaller destination if needed.
- It iterates over every surviving slice, scans the `GFC_UINTEGER_16` values along the reduced axis, and stores the 1-based location of the minimum unsigned 16-byte element into the destination.
- `back` governs tie behavior by switching from strict `<` to `<=`.
- The numeric generator seeds comparisons with `GFC_UINTEGER_16_INFINITY` or `GFC_UINTEGER_16_HUGE`; optional `GFC_UINTEGER_16_QUIET_NAN` logic is also present.
- `mminloc1_8_m16` performs the same reduction while traversing a conforming logical mask. It skips false elements and writes `0` when no true entry is found in a slice.
- `sminloc1_8_m16` delegates when the scalar mask is null or true and otherwise zero-fills the entire result array after shape setup.

## Dependencies
- Compile-time guards: `HAVE_GFC_UINTEGER_16` and `HAVE_GFC_INTEGER_8`.
- Shared descriptor ABI and runtime helpers from libgfortran.
- Optional logical-16 and quiet-NaN macro support depending on target configuration.

## Integration points
- Used by front-end-lowered `MINLOC` calls for wide unsigned integer arrays.
- Part of the generator-produced specialization lattice under `libgfortran/generated/`.
- Relies on shared bounds-check and descriptor allocation code paths, not bespoke logic.

## Risks
- `UINTEGER(16)` support is likely uncommon and therefore a higher-risk, lower-coverage target variant.
- The result kind remains 8 bytes; correctness assumes reduced-dimension positions fit in `GFC_INTEGER_8`.
- Mask extent mismatches are only diagnosed in bounds-check builds.
- Any generator bug in unsigned comparison or sentinel selection would affect correctness across this rare path.

## Test/build signals
- Relevant signals include:
  - successful builds with `HAVE_GFC_UINTEGER_16`,
  - runtime `MINLOC` tests for unsigned 16-byte arrays,
  - tie cases with `BACK`,
  - all-false array masks and false scalar masks,
  - checked builds that validate result and mask descriptor consistency.
