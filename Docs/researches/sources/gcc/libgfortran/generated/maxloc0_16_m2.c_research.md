# Research: sources/gcc/libgfortran/generated/maxloc0_16_m2.c

## Purpose
This file implements the generated `MAXLOC` runtime for 2-byte unsigned integer arrays, returning `INTEGER(16)` coordinates. It covers the ordinary intrinsic, array mask handling, and scalar logical mask handling.

## Important APIs/Data Structures
- `maxloc0_16_m2`, `mmaxloc0_16_m2`, `smaxloc0_16_m2`.
- `gfc_array_m2` backed by `GFC_UINTEGER_2`.
- `gfc_array_i16` for the returned location vector and `gfc_array_l1` for normalized mask traversal.
- Libgfortran descriptor macros and bounds helpers.

## Control Flow
- Rejects rank-0 input and lazily allocates a one-dimensional result vector whose length equals the source rank.
- Gathers per-dimension extents and strides; empty arrays return all-zero coordinates.
- The unmasked scan initializes the answer to ones and chooses zero as the unsigned minimum fallback, then updates the answer while iterating descriptor-order elements.
- `back` selects first-maximum or last-maximum semantics by switching between `>` and `>=`.
- The masked function validates mask extents under bounds-check mode, converts the logical mask to byte-addressable form, and only considers elements where `*mbase` is true.
- The scalar-mask function is a small wrapper around delegation or zero-fill.

## Dependencies
- `libgfortran.h`, `<assert.h>`, `runtime_error`, `xmallocarray`, descriptor bounds helpers, and `GFOR_POINTER_TO_L1`.

## Integration Points
- Serves compiler-generated `MAXLOC` lowering for unsigned 2-byte arrays.
- Follows the same generated traversal skeleton as the other unsigned and signed numeric variants.

## Risks
- All traversal is descriptor-driven, so miscomputed strides in callers would corrupt results.
- Zero as the initial maximum sentinel is correct for unsigned data but makes tie behavior on zero-heavy arrays significant.
- Checks for mask/result conformance are omitted unless bounds checking is active.
- Unexpected logical kind widths still fail at runtime.

## Test/Build Signals
- Build guards: `HAVE_GFC_UINTEGER_2` and `HAVE_GFC_INTEGER_16`.
- The file itself has no tests; expected validation comes from libgfortran `MAXLOC` regression coverage for unsigned kinds and masks.
