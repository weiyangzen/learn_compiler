# Research: sources/gcc/libgfortran/generated/maxloc1_4_m1.c

## Purpose
This file implements generated `MAXLOC` support for `gfc_array_m1` sources backed by `GFC_UINTEGER_1`, returning locations in `gfc_array_i4`. It is the unsigned one-byte variant used for dimensional reductions with optional `BACK`, array masks, and scalar masks.

## Important APIs/data structures
- `maxloc1_4_m1(...)` performs the unmasked reduction.
- `mmaxloc1_4_m1(...)` performs the reduction under a logical array mask.
- `smaxloc1_4_m1(...)` handles scalar logical masks.
- `gfc_array_m1` source descriptors expose `GFC_UINTEGER_1` storage; `gfc_array_i4` stores the one-based locations.
- Iteration state is tracked through `count`, `extent`, `sstride`, `dstride`, and `mstride`.

## Control flow
The plain entry validates `DIM`, computes source extents and strides, allocates or validates the destination descriptor, and scans each slice along the reduced dimension. It initializes `maxval` to zero when no unsigned infinity macro is available, updates the stored location on larger values or equal values when `BACK=.TRUE.`, and writes zero when the reduced extent is empty. `mmaxloc1_4_m1` delegates to the plain reducer for null masks; otherwise it converts the mask to logical-kind-1 storage, optionally checks extents, and reduces only over true mask entries after finding the first eligible candidate. `smaxloc1_4_m1` delegates on null or true scalar masks and otherwise constructs the output shape and fills it with zeros.

## Dependencies
The implementation includes `libgfortran.h` and `assert.h` and is compiled only when `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_4` are defined. It uses the same runtime helpers as numeric siblings: `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`. The shared template also emits inactive `GFC_UINTEGER_1_QUIET_NAN` conditionals.

## Integration points
The libgfortran ABI exports `maxloc1_4_m1`, `mmaxloc1_4_m1`, and `smaxloc1_4_m1`. GCC can target these symbols for `MAXLOC` calls over this unsigned one-byte source representation with four-byte location results.

## Risks
Unsigned initialization differs from the signed integer variants because the natural minimum fallback is zero. If the generator ever confuses signed and unsigned templates, location results would be silently wrong. Mask and descriptor logic is otherwise shared, so a bug in the common template would affect this file and all sibling `m*` variants.

## Test/build signals
This file appears in the build only when the unsigned one-byte kind exists. There is no local test harness. Good regression coverage would include values near zero and the unsigned maximum, equal maxima under both `BACK` modes, null vs non-null masks, all-false masks, and zero-length reduced dimensions.
