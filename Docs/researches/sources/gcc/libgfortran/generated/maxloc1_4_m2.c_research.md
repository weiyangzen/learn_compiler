# Research: sources/gcc/libgfortran/generated/maxloc1_4_m2.c

## Purpose
This generated source implements `MAXLOC` for `gfc_array_m2` inputs backed by `GFC_UINTEGER_2`, with locations returned in `gfc_array_i4`. It is the unsigned two-byte specialization for reductions over a chosen dimension with optional `BACK` and `MASK`.

## Important APIs/data structures
- `maxloc1_4_m2(...)` is the unmasked reduction entry point.
- `mmaxloc1_4_m2(...)` is the array-mask variant.
- `smaxloc1_4_m2(...)` is the scalar-mask variant.
- `gfc_array_m2` stores source shape and `GFC_UINTEGER_2` data; `gfc_array_i4` stores output locations.
- The explicit loop nest is driven by `count`, `extent`, `sstride`, `dstride`, and `mstride`.

## Control flow
The plain reducer validates `DIM`, gathers extents and strides for all retained dimensions, allocates or checks the destination descriptor, and scans each reduced slice. It seeds the running maximum from the unsigned minimum fallback, updates the one-based location on greater values or ties under `BACK=.TRUE.`, and stores zero if the reduced dimension is empty. The masked reducer either delegates to the plain path for a null mask or converts the mask descriptor to logical-kind-1 storage, checks extents under bounds checking, and limits the scan to true mask entries. The scalar-mask reducer skips all source reads and writes zeros across the result when the scalar mask is false.

## Dependencies
This file includes `libgfortran.h` and `assert.h`, and is guarded by `HAVE_GFC_UINTEGER_2` plus `HAVE_GFC_INTEGER_4`. It relies on `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`. Generated `GFC_UINTEGER_2_QUIET_NAN` conditionals are inherited from the common template.

## Integration points
`export_proto(...)` exposes `maxloc1_4_m2`, `mmaxloc1_4_m2`, and `smaxloc1_4_m2`. The frontend can call these symbols when lowering `MAXLOC` over this unsigned two-byte array representation.

## Risks
Because the source descriptor type name does not spell out "unsigned" directly, it is easy for maintainers to misread the value-domain assumptions. Unsigned minimum seeding and `BACK` tie handling are the main type-specific semantics to preserve. Noncontiguous masks remain dependent on correct byte-stride interpretation.

## Test/build signals
Build success is controlled by preprocessor guards and libgfortran integration. There is no direct self-test in this file. Valuable regression cases would include zero values, maximal unsigned values, equal-maximum ties, array and scalar masks, and shape validation under bounds checking.
