# Research: sources/gcc/libgfortran/m4/cshift0.m4

## Purpose
`cshift0.m4` generates helper implementations for `CSHIFT` with a scalar shift count. It handles arbitrary-rank descriptors and optimizes the common contiguous case with block copies.

## Important APIs/data structures
- Generates `cshift0_<rtype_code>` for each supported element type.
- Uses descriptor stride/extent macros, `index_type` counters, and raw element pointers.
- Uses `memcpy` when source and destination sections are contiguous.

## Control flow
- The generated function identifies the shifted dimension and computes per-dimension traversal metadata for all remaining axes.
- For contiguous multi-dimensional cases with `which > 0`, it collapses the operation into a blocked one-dimensional interpretation.
- It normalizes the shift modulo the length, then for each section performs either two block moves or element-by-element copying.
- A manual nested-loop counter advances through all sections outside the shifted dimension.

## Dependencies
- Includes `libgfortran.h` and `string.h`.
- Depends on descriptor layout and `GFC_MAX_DIMENSIONS` from runtime headers.

## Integration points
- `libgfortran.h` declares the generated helpers and higher-level `CSHIFT` dispatchers call them when the shift argument is scalar.
- This template provides the typed backend reused by more generic `CSHIFT` frontends.

## Risks
- The optimization that treats some higher-dimensional contiguous cases as blocked one-dimensional shifts is correct only if stride assumptions remain valid.
- Zero extents, negative shifts, and zero strides are all normalized manually, so subtle descriptor changes could break edge cases.
- The counter-based section traversal is performance-friendly but not easy to reason about during debugging.

## Test/build signals
- Different element kinds generate separate functions, so build coverage depends on configured scalar type support.
- Good runtime coverage should include contiguous and noncontiguous descriptors, negative shifts, and non-leading shift dimensions.
