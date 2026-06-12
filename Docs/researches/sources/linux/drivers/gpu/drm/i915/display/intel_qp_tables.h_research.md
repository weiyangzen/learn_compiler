# Research: sources/linux/drivers/gpu/drm/i915/display/intel_qp_tables.h

## Purpose

`intel_qp_tables.h` declares the public lookup API for DSC QP range tables implemented in `intel_qp_tables.c`.

## Important APIs/data structures

- `intel_lookup_range_min_qp(int bpc, int buf_i, int bpp_i, bool is_420)` returns the minimum QP for a DSC buffer range.
- `intel_lookup_range_max_qp(int bpc, int buf_i, int bpp_i, bool is_420)` returns the maximum QP for a DSC buffer range.
- The API uses `u8` return values and leaves table dimensions and storage private to the C file.

## Control flow

This header has no runtime control flow. It allows DSC configuration code to request QP values without including the large static table definitions.

## Dependencies

- Includes `<linux/types.h>` for `u8` and `bool`.
- Depends on callers knowing valid BPC values, buffer-range row indices, and BPP column indices.

## Integration points

- Used by display DSC code that constructs rate-control range parameters.
- Keeps the table implementation hidden, reducing recompilation and avoiding direct table coupling.

## Risks

- The function contract does not expose valid index ranges, so misuse can cause out-of-bounds table access in the implementation.
- Unsupported `bpc` returns 0 after a missing-case warning, which may silently create bad compression parameters if the warning is missed.

## Test/build signals

- Header changes should compile in all DSC users.
- Functional validation should compare PPS/QP programming for supported BPC and chroma formats against expected values.
