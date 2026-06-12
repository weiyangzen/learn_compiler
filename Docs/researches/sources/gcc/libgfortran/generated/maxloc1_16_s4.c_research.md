# Research: sources/gcc/libgfortran/generated/maxloc1_16_s4.c

## Purpose
This unit is the wide-character storage variant of generated `MAXLOC`, reducing `gfc_array_s4` inputs to `gfc_array_i16` locations. It implements lexicographic maximum-location selection across fixed-length strings with support for `DIM=`, `BACK=`, logical array masks, and scalar logical masks.

## Important APIs/data structures
- `maxloc1_16_s4(...)` is the plain reducer and accepts `string_len`.
- `mmaxloc1_16_s4(...)` adds logical array mask handling.
- `smaxloc1_16_s4(...)` handles scalar logical masks.
- `compare_fcn(...)` compares `GFC_UINTEGER_4` string storage with `memcmp` or `memcmp_char4`.
- `gfc_array_s4`, `gfc_array_i16`, and the local `count`/`extent`/stride arrays drive explicit descriptor-based iteration.

## Control flow
`maxloc1_16_s4` validates the requested reduction dimension, computes the reduced extent, and multiplies every source stride by `string_len` so each increment lands on the next whole string object. After allocating or validating the result descriptor, it iterates each outer slice, keeps a pointer to the current winning string, and writes the one-based location of the lexicographically maximal element. `BACK=.TRUE.` updates on `compare_fcn(...) >= 0`; otherwise ties are preserved by updating only on `> 0`. `mmaxloc1_16_s4` either delegates to the plain path for a null mask or normalizes a logical mask to byte-addressable `GFC_LOGICAL_1` storage, checks shape compatibility when bounds checking is enabled, and reduces only across true entries. `smaxloc1_16_s4` is mostly a zero-fill wrapper for the false scalar-mask case.

## Dependencies
The file depends on `libgfortran.h`, `string.h`, and `assert.h`, and is compiled only when `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_16` are available. Supporting runtime services include `memcmp_char4`, `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`.

## Integration points
The exported runtime ABI symbols are `maxloc1_16_s4`, `mmaxloc1_16_s4`, and `smaxloc1_16_s4`. They are the direct lowering target for `MAXLOC` on wide-character arrays whose location result kind is `INTEGER(16)`.

## Risks
The same generated template must get both string-length scaling and rank-reduced descriptor construction correct. Wide-character comparison relies on raw storage ordering through `compare_fcn`, so encoding or layout mismatches would be hard to diagnose. The false scalar-mask fast path never touches source data, which is correct but easy to overlook during debugging. As with other variants, malformed descriptors are caught only partially when bounds checking is disabled.

## Test/build signals
Successful inclusion depends on the kind guard and clean compilation into libgfortran. There are no local assertions beyond the shared runtime checks. Useful regression tests would cover equal strings with `BACK`, differing strings under wide-character storage, all-false masks, empty dimensions, and caller-provided output descriptors of the expected rank and extents.
