# Research: sources/gcc/libgfortran/m4/eoshift1.m4

## Purpose
`eoshift1.m4` generates `EOSHIFT` implementations that use a scalar boundary value or implicit filler. It handles array-valued shifts while filling vacated elements from either `BOUND` or a default blank/zero pattern.

## Important APIs/data structures
- Internal generic helper `eoshift1(...)` over `gfc_array_char`.
- Exported wrappers `eoshift1_<atype_kind>`, `_char`, and `_char4`.
- Uses descriptor macros, `size0`, `bounds_equal_extents`, `bounds_reduced_extents`, and raw byte copying with `memcpy`/`memset`.

## Control flow
- The generic helper allocates or validates the return descriptor, validates the reduced-rank shift array, and computes byte-based traversal metadata.
- For each section it reads the shift, clamps oversize magnitudes to the dimension length, copies surviving elements, then fills the vacated tail or head.
- Fill behavior comes from `pbound` when provided; otherwise it repeats `filler` across each element, with wrappers selecting `"\0"`, `" "`, or a char4 space.
- Separate wrappers provide ABI-compatible entry points for intrinsic and character-specific calls.

## Dependencies
- Includes `libgfortran.h`, `string.h`, and `iparm.m4`.
- Depends on descriptor byte-stride macros and allocation helpers from the runtime.

## Integration points
- Implements the `EOSHIFT` variant where `BOUND` is scalar storage or omitted.
- Character wrappers ensure hidden-length arguments are accepted even though the generic engine uses descriptor element size.

## Risks
- Fill replication logic for multi-byte character kinds depends on `filler_len` matching element encoding width.
- Shift clamping differs from modulo-based circular shifts, so confusing `CSHIFT` and `EOSHIFT` semantics would cause wrong results.
- Byte-based traversal must stay consistent with descriptor element sizes, especially for characters and derived encodings.

## Test/build signals
- Bounds-check branches suggest tests should cover both caller-provided and runtime-allocated result descriptors.
- Character and char4 wrappers indicate ABI-sensitive build coverage on platforms with wide-character internal units.
