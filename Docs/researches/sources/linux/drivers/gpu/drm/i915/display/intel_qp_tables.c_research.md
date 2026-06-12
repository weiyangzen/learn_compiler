# Research: sources/linux/drivers/gpu/drm/i915/display/intel_qp_tables.c

## Purpose

`intel_qp_tables.c` provides static DSC rate-control quantization parameter lookup tables for RGB/4:4:4 and YCbCr 4:2:0 modes at 8, 10, and 12 bits per component. It exports helpers that return per-buffer-range minimum and maximum QP values based on bits-per-component, buffer range index, BPP index, and chroma format.

## Important APIs/data structures

- Exported functions: `intel_lookup_range_min_qp()` and `intel_lookup_range_max_qp()`.
- Table groups include `rc_range_min/maxqp444_{8,10,12}bpc` and `rc_range_min/maxqp420_{8,10,12}bpc`.
- `DSC_NUM_BUF_RANGES` defines the row count through DRM DSC headers.
- Per-format BPP column counts are defined as `RC_RANGE_QP444_*_MAX_NUM_BPP` and `RC_RANGE_QP420_*_MAX_NUM_BPP`.
- `PARAM_TABLE()` dispatches a requested `bpc` to the matching table and returns the indexed value.

## Control flow

The lookup helpers compare `bpc` against 8, 10, and 12. For the matching bit depth, `PARAM_TABLE()` selects the 4:2:0 or 4:4:4 table and returns `[buf_i][bpp_i]`. If `bpc` is unsupported, `MISSING_CASE(bpc)` is emitted and the helper returns 0.

## Dependencies

- Includes `<drm/display/drm_dsc.h>` for DSC constants.
- Includes `intel_display_utils.h` for `MISSING_CASE()`.
- Includes `intel_qp_tables.h` for public prototypes.

## Integration points

- DSC PPS/rate-control setup code can call these helpers to fill DSC range parameter min/max QP fields.
- The table indexing assumes the caller has converted the requested target BPP into the correct half-BPP-step column index and passes a valid DSC buffer range row.

## Risks

- The helpers do not bounds-check `buf_i` or `bpp_i`; callers must guarantee valid indices for the selected format and BPC.
- The 4:2:0 comments note that PPS `bits_per_pixel` is double the target BPP, so caller-side index conversion is easy to get wrong.
- Table edits are high-risk because values encode DSC C-model behavior and visual quality/compression limits.

## Test/build signals

- Build coverage should compile the static table dimensions against `DSC_NUM_BUF_RANGES`.
- Unit or integration tests should validate representative 8/10/12 bpc and 4:4:4/4:2:0 lookups, invalid `bpc` handling, and DSC output matching expected PPS range parameters.
