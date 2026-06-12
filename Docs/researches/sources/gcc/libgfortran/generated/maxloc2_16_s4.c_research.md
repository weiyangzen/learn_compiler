# Research: sources/gcc/libgfortran/generated/maxloc2_16_s4.c

## Purpose
Provides the scalar `MAXLOC` runtime implementation for rank-1 `CHARACTER(kind=4)` arrays with an `INTEGER(16)` result index.

## Important APIs/data structures
- Exported entry points: `maxloc2_16_s4`, `mmaxloc2_16_s4`, `smaxloc2_16_s4`.
- Operates on `gfc_array_s4` source descriptors and optional `gfc_array_l1` mask descriptors.
- `compare_fcn` encapsulates character comparison over `len` elements.
- Uses simple scalar temporaries (`ret`, `sstride`, `extent`, `maxval`) instead of allocating result descriptors.

## Control flow
- `maxloc2_16_s4` returns `0` for empty extent, then scans linearly through the first dimension and records the winning 1-based position.
- `mmaxloc2_16_s4` converts arbitrary logical-kind masks to logical-kind-1 access, seeds from the first true mask element, then continues the lexicographic comparison only on selected entries.
- `smaxloc2_16_s4` short-circuits false scalar masks to `0`; true or absent scalar masks reuse the unmasked routine.

## Dependencies
- `libgfortran.h` for descriptor and mask helpers.
- `<stdlib.h>`, `<string.h>`, `<assert.h>`.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_4) && defined(HAVE_GFC_INTEGER_16)`.

## Integration points
- Part of libgfortran’s generated character `MAXLOC` family, specialized for kind-4 storage and 16-byte integer results.
- Exported symbols are consumed by lowered intrinsic calls, not by standalone user code.

## Risks
- Character ordering follows runtime memory comparison semantics.
- All masking logic assumes the mask shape already matches the source; this file does not perform multidimensional extent validation because it is the scalar rank-1 form.
- Tie behavior depends on the `back` flag and should be tested explicitly.

## Test/build signals
- No local build script or test harness is embedded.
- Compiles only when both `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_16` are available.
- Good regression signals are empty input, first-true-mask seeding, and equal-string ties with both `back` values.
