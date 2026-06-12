# Research: sources/linux/drivers/gpu/drm/gma500/gma_display.h

## Purpose
This header declares common GMA500 display, CRTC, encoder, and clock helper APIs and defines shared PLL data structures.

## Important APIs/Data Structures
Important structures are `gma_clock_t`, `gma_range_t`, `gma_p2_t`, `gma_limit_t`, and `gma_clock_funcs`. The header declares pipe helpers, base programming, LUT, DPMS, CRTC lifecycle, page flip, save/restore, `gma_crtc_funcs`, encoder helpers, and PLL validation/search functions.

## Control Flow
Only declarations and structure definitions are present; no runtime flow exists in the header.

## Dependencies
Includes Linux runtime PM and DRM vblank types, and forward-declares DRM encoder/mode-set types. Implementations depend on broader DRM CRTC and psb private types.

## Integration Points
Cedarview display code provides a `gma_clock_funcs` instance and uses `gma_limit_t`. Common and chipset-specific output files include this header for CRTC/encoder helpers and PLL functions.

## Risks
The PLL structures encode hardware policy through function pointers and ranges; wrong limits can pass compile but fail modes at runtime. Some declarations expose legacy DRM helper interfaces, so DRM API changes may require coordinated updates.

## Test/Build Signals
Compile signal is successful inclusion by display and output files. Runtime signal is correct CRTC operation and PLL selection through the declared APIs.
