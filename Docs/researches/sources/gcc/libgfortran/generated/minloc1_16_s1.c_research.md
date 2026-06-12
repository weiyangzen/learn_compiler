# Research: sources/gcc/libgfortran/generated/minloc1_16_s1.c

## Purpose
This file implements the CHARACTER(kind=1) variant of `MINLOC` reduced along a selected dimension, returning `INTEGER(16)` positions for each output slice. It exports `minloc1_16_s1`, `mminloc1_16_s1`, and `sminloc1_16_s1`.

## Important APIs/data structures
- Source descriptor type `gfc_array_s1` is traversed as `const GFC_UINTEGER_1 *` character storage.
- Result indices use `gfc_array_i16`; optional masks use `gfc_array_l1`.
- `string_len` is an explicit argument and scales source strides and reduction-axis delta from element counts to byte/code-unit offsets.
- `compare_fcn` provides lexicographic comparison via `memcmp` or `memcmp_char4`.
- Descriptor helpers allocate and validate the reduced-rank result descriptor.

## Control flow
- `minloc1_16_s1` validates `DIM`, computes the reduced rank, and multiplies data strides by `string_len` so traversal lands on successive character elements rather than bytes of one string.
- It allocates the reduced output descriptor if needed and returns early on empty output extents.
- For each slice, it scans the reduced axis and tracks the best string pointer in `minval`; `back` selects first-vs-last equal minimum using `< 0` or `<= 0` from `compare_fcn`.
- Unlike numeric variants, the plain character reducer initializes `result = 0` and `minval = NULL`, then updates on the first encountered element; `len <= 0` still yields zero.
- `mminloc1_16_s1` first searches for the first true mask element in a slice to seed `minval`, then continues comparing only masked-in strings; fully masked slices stay zero.
- `sminloc1_16_s1` handles scalar masks: it delegates when the scalar mask is absent or true, and otherwise allocates/validates the reduced output shape and fills it with zeros.

## Dependencies
- `libgfortran.h` for descriptors, allocation, runtime diagnostics, and mask conversion.
- `<string.h>` for `memcmp`.
- `<assert.h>` for template consistency.

## Integration points
- Called by libgfortran for `MINLOC` over CHARACTER(kind=1) arrays with an explicit reduction dimension and `INTEGER(16)` result kind.
- Integrates with the same descriptor ABI as numeric reducers but uses character-length-aware stride scaling and comparison helpers.
- Shares overall control structure with `minloc1_16_*` siblings while specializing comparison semantics for lexicographic string ordering.

## Risks
- Correctness depends on every source stride being multiplied by `string_len`; missing that scaling would corrupt traversal for non-scalar strings.
- Lexicographic comparison is raw-memory-based, so semantics follow runtime storage ordering rather than locale-specific collation.
- Character and mask traversal use different stride units, increasing the chance of subtle desynchronization bugs on strided sections.
- Because this is generated code, fixes should land in the generator template rather than this leaf file.

## Test/build signals
- Build requires `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_16`.
- Important tests include equal strings with `back` toggled, variable `string_len`, all-false array masks, scalar false masks, and non-contiguous character sections.
- Runtime validation covers invalid `DIM`, return-shape mismatches, and unsupported logical mask sizes.
