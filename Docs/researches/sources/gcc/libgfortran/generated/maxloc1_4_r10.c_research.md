# Research: sources/gcc/libgfortran/generated/maxloc1_4_r10.c

## Purpose
This generated runtime file implements `MAXLOC` for `gfc_array_r10` source arrays with `gfc_array_i4` location results. It is the extended-precision `REAL(10)` specialization used for dimensional reductions with optional `BACK` and mask handling.

## Important APIs/data structures
- `maxloc1_4_r10(...)` is the plain reduction entry point.
- `mmaxloc1_4_r10(...)` adds logical array mask handling.
- `smaxloc1_4_r10(...)` handles scalar logical masks.
- `gfc_array_r10` carries source values and descriptor metadata; `gfc_array_i4` stores the rank-reduced locations.
- Local `count`, `extent`, `sstride`, `dstride`, and `mstride` arrays manage slice-by-slice iteration.

## Control flow
The unmasked path validates `DIM`, computes the reduced-axis length and stride, and either allocates the destination descriptor or validates the provided one. For each outer slice it seeds `maxval` from `-GFC_REAL_10_INFINITY` or `-GFC_REAL_10_HUGE`, scans all elements on the reduced axis, and records the one-based index of the maximum value. `BACK=.TRUE.` changes ties from first-hit to last-hit by switching the comparison from `>` to `>=`. Empty reductions write zero. The masked path either delegates to the plain reducer when the mask is null or normalizes mask storage and scans only true mask entries after enforcing shape equality in bounds-checking mode. The scalar-mask path delegates when the scalar mask is absent or true and otherwise zero-fills the whole result.

## Dependencies
The file depends on `libgfortran.h` and `assert.h`, guarded by `HAVE_GFC_REAL_10` and `HAVE_GFC_INTEGER_4`. Runtime helpers used here are `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`. Floating-point-specific conditional branches cover `GFC_REAL_10_QUIET_NAN` behavior.

## Integration points
The exported symbols are `maxloc1_4_r10`, `mmaxloc1_4_r10`, and `smaxloc1_4_r10`. These are the ABI targets for `MAXLOC` calls over `REAL(10)` arrays when the location result kind is four bytes.

## Risks
Extended-precision builds can vary by platform, so this specialization may receive less routine testing than `REAL(4)` and `REAL(8)`. NaN handling is template-controlled and must stay consistent with the rest of the real variants. Because result locations are four-byte integers, frontend/runtime pairing must remain exact.

## Test/build signals
Compilation is conditional on extended-real support and successful libgfortran integration. The file has no self-contained tests. Useful regression coverage would include NaNs, equal maxima under both `BACK` modes, all-false masks, empty reductions, and preallocated destination descriptors.
