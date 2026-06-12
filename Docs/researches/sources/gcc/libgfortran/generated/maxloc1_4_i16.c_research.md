# Research: sources/gcc/libgfortran/generated/maxloc1_4_i16.c

## Purpose
This file is the `INTEGER(16) -> INTEGER(4)` generated specialization of libgfortran's `MAXLOC` runtime. It computes maximum locations for `gfc_array_i16` inputs along a requested dimension, with optional `BACK` tie resolution and both mask forms.

## Important APIs/data structures
- `maxloc1_4_i16(...)` is the unmasked reducer.
- `mmaxloc1_4_i16(...)` adds logical array mask semantics.
- `smaxloc1_4_i16(...)` handles scalar logical masks.
- `gfc_array_i16` supplies source extents/strides, while `gfc_array_i4` holds the rank-reduced location result.
- Traversal state is stored in `count`, `extent`, `sstride`, `dstride`, and `mstride`.

## Control flow
`maxloc1_4_i16` translates `DIM` to zero-based indexing, rejects out-of-range dimensions with `runtime_error`, computes the source slice length and stride, and allocates or validates the result descriptor. It walks every nonreduced slice, initializes `maxval` from `-GFC_INTEGER_16_INFINITY` or `(-GFC_INTEGER_16_HUGE - 1)`, and writes the one-based position of the winning element, or zero when the reduced axis is empty. The masked entry either delegates to the plain reducer when `mask == NULL` or converts the mask descriptor to a `GFC_LOGICAL_1` view, enforces matching extents in bounds-checking mode, and considers only true mask elements. The scalar-mask entry avoids source traversal entirely when the scalar mask is false by producing an all-zero result array of the proper rank and extents.

## Dependencies
The file includes `libgfortran.h` and `assert.h`, and is compiled only when `HAVE_GFC_INTEGER_16` and `HAVE_GFC_INTEGER_4` are present. It uses `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`. Like sibling integer variants, it still carries generated `GFC_INTEGER_16_QUIET_NAN` branches even though normal integer builds do not define them.

## Integration points
The exported ABI surface is `maxloc1_4_i16`, `mmaxloc1_4_i16`, and `smaxloc1_4_i16`. GCC's lowering for `MAXLOC` over `INTEGER(16)` arrays can call these symbols directly when the location result kind is four bytes.

## Risks
Returning `INTEGER(4)` means the location result kind is narrower than the source element kind, so callers depend on the frontend choosing the correct specialization. The manual loop nest is sensitive to descriptor corruption and rank bookkeeping errors. Mask conversion relies on supported logical storage sizes only. Template drift would propagate the same bug to every other `maxloc1_4_*` variant.

## Test/build signals
Successful compilation requires both kind macros to be available. There is no standalone test harness in the file. Useful regression cases include huge negative source values, equal maxima with `BACK`, masked slices with no true entries, scalar false masks, and validation of preallocated `gfc_array_i4` result descriptors.
