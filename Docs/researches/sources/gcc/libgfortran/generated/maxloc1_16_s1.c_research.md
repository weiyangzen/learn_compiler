# Research: sources/gcc/libgfortran/generated/maxloc1_16_s1.c

## Purpose
This generated file implements `MAXLOC` for `CHARACTER` storage represented by `gfc_array_s1`, returning locations in a `gfc_array_i16`. It handles lexicographic comparison across fixed-length strings, supports `BACK=`, and provides plain, masked, and scalar-mask entry points for the single-byte character storage variant.

## Important APIs/data structures
- `maxloc1_16_s1(...)` performs the unmasked string reduction and takes an extra `gfc_charlen_type string_len` argument.
- `mmaxloc1_16_s1(...)` applies a logical array mask before comparing candidate strings.
- `smaxloc1_16_s1(...)` handles a scalar logical mask.
- `compare_fcn(...)` centralizes lexicographic comparison, using `memcmp` for one-byte storage and `memcmp_char4` when that template path is reused with wider units.
- `gfc_array_s1` and `gfc_array_i16` descriptors, plus local stride/count arrays, drive traversal.

## Control flow
The unmasked path validates `DIM`, computes the reduction length, and multiplies source strides by `string_len` so pointer arithmetic advances by whole string records rather than code units. It allocates or validates the result descriptor, then walks every outer slice and compares candidate strings through `compare_fcn`. `maxval` is stored as a pointer to the current winning string, and `result` stays zero only when the reduction length is empty. The `back` flag switches tie behavior between `>= 0` and `> 0` comparison outcomes. The masked path either delegates to the plain path when `mask == NULL` or normalizes the mask descriptor and searches for the first true element before continuing lexicographic comparisons among masked-in strings. The scalar-mask path delegates for null/true masks and otherwise constructs the rank-minus-one result shape and fills it with zeros.

## Dependencies
The file includes `libgfortran.h`, `string.h`, and `assert.h`. It is guarded by `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_16`. Besides descriptor macros and `xmallocarray`, it depends on `memcmp_char4`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`.

## Integration points
`export_proto(...)` exposes `maxloc1_16_s1`, `mmaxloc1_16_s1`, and `smaxloc1_16_s1`. The frontend can call these symbols for `MAXLOC` over fixed-length character arrays stored in one-byte elements, passing the runtime string length explicitly.

## Risks
String stride math is easy to break because every source stride must be scaled by `string_len`. Lexicographic ordering depends on raw storage comparison, so any mismatch between frontend character layout and `compare_fcn` assumptions would produce silent ordering bugs. Mask normalization shares the same nondefault logical-kind risk as numeric siblings. Because `maxval` is a pointer into source storage, aliasing or malformed descriptors would be especially dangerous if callers violate runtime contracts.

## Test/build signals
The file is present only when both the character storage kind and `INTEGER(16)` support exist. There is no local test code. High-value coverage would include strings with equal prefixes, different trailing blanks or code units, `BACK` tie selection, all-false masks returning zero, empty reductions, and shape validation when result and mask descriptors are preallocated.
