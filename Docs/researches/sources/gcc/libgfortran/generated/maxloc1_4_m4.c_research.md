# Research: sources/gcc/libgfortran/generated/maxloc1_4_m4.c

## Purpose
This file is the `gfc_array_m4` / `GFC_UINTEGER_4` `MAXLOC` specialization with `gfc_array_i4` results. It handles the common dimensional reduction mechanics, `BACK` tie rules, array-mask filtering, and scalar-mask zero-fill behavior for this unsigned four-byte source kind.

## Important APIs/data structures
- `maxloc1_4_m4(...)` performs the unmasked reduction.
- `mmaxloc1_4_m4(...)` performs the masked reduction.
- `smaxloc1_4_m4(...)` handles a scalar mask.
- `gfc_array_m4` descriptors expose `GFC_UINTEGER_4` source storage; `gfc_array_i4` is the rank-reduced destination.
- Local arrays `count`, `extent`, `sstride`, `dstride`, and `mstride` manage slice traversal.

## Control flow
`maxloc1_4_m4` validates the reduction dimension, computes the reduced-axis length and stride, and allocates the result descriptor when the caller passes `base_addr == NULL`. It then iterates each outer slice, initializes `maxval` to the unsigned minimum fallback, and updates the stored location when the current element exceeds the running maximum or ties under `BACK=.TRUE.`. If the reduced dimension is empty, the written location is zero. `mmaxloc1_4_m4` short-circuits to the plain implementation for null masks; otherwise it converts mask storage to `GFC_LOGICAL_1`, checks extent equality under bounds checking, and scans only true mask elements. `smaxloc1_4_m4` either delegates or fills the full destination with zeros when the scalar mask is false.

## Dependencies
The file depends on `libgfortran.h` and `assert.h`, and is compiled only when `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_4` are defined. Runtime helpers include `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`. The generator also leaves in conditional `GFC_UINTEGER_4_QUIET_NAN` code paths.

## Integration points
The exported ABI symbols are `maxloc1_4_m4`, `mmaxloc1_4_m4`, and `smaxloc1_4_m4`. They are used by lowered `MAXLOC` calls whose source kind and result kind match this specialization.

## Risks
Since both source and destination use four-byte scalar kinds, human readers can easily miss that the source values are unsigned while the result values are signed locations. Bugs in the shared loop-carry logic would affect both masked and unmasked scans. Shape checks in the scalar false-mask path are separate from the array-mask path and need to remain consistent.

## Test/build signals
This file's only build signal is successful compilation under the kind guard. It ships no standalone tests. Regression coverage should stress unsigned ordering, equal-value ties, false scalar masks, nontrivial array masks, empty reductions, and preallocated result descriptors.
