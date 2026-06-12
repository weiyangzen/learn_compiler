# Research: sources/linux/drivers/gpu/drm/msm/msm_dsc_helper.h

## Purpose
Provides a tiny msm-specific helper for common Display Stream Compression byte-per-line calculations shared by timing engine, DSI, and DP code.

## Important APIs and Data Structures
The only API is `msm_dsc_get_bytes_per_line(const struct drm_dsc_config *dsc)`, which returns `dsc->slice_count * dsc->slice_chunk_size`.

## Control Flow
There is no branching beyond the inline return expression. Callers pass a populated DRM DSC config and receive a line-byte count before applying interface-specific conversions.

## Dependencies
Depends on `<drm/display/drm_dsc_helper.h>`, `<drm/display/drm_dsc.h>` indirectly through the included helper, and Linux math headers. It uses `struct drm_dsc_config`.

## Integration Points
Intended for msm DSI, DP, and timing-engine code that need a shared interpretation of DSC bytes per line before applying widebus or interface divisor details.

## Risks
The helper assumes `slice_count` and `slice_chunk_size` are already valid and overflow-safe for `u32`. It intentionally does not include DSI/DP-specific post-processing, so callers must not treat it as final pixel-clock or interface-clock math.

## Test and Build Signals
Build signal is successful inclusion in DSC-capable msm code. Unit-style validation can compare expected bytes per line for known DSC configs, especially multi-slice modes.
