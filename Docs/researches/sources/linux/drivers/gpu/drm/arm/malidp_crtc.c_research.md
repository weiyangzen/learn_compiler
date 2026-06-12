# Research: sources/linux/drivers/gpu/drm/arm/malidp_crtc.c

## Purpose
Implements Mali-DP CRTC operations: mode validation, enable/disable, vblank control, custom CRTC state, gamma/CTM validation, scaler setup validation, rotation-memory accounting, and CRTC initialization.

## Important APIs/Data Structures
- `struct malidp_crtc_state` extends DRM CRTC state with gamma coefficients, color-adjust coefficients, scaler configuration, and scaled-plane mask.
- `malidp_crtc_atomic_check()` validates rotation memory, writeback-only connector changes, gamma, CTM, and scaling.
- `malidp_generate_gamma_table()` converts a 4096-entry DRM LUT into 64 hardware coefficient entries.
- `malidp_crtc_atomic_check_ctm()` converts DRM S31.32 CTM values into hardware Q3.12 coefficients.
- `malidp_crtc_init()` initializes planes, CRTC, color management, and scaler enhancer coefficients.

## Control Flow
Mode validation checks whether the pixel clock can be generated exactly when a nonzero clock is requested. Atomic enable powers the device, converts the adjusted mode to `videomode`, enables and sets the pixel clock, programs hardware via the variant `modeset()` hook, leaves config mode, and enables vblank. Atomic disable disables planes, stops vblank, enters config mode, disables the pixel clock, and releases runtime PM. Atomic check first accounts for rotation/compression memory across planes, then suppresses modesets caused only by memory-write connector changes, then validates color and scaler state.

## Dependencies
- DRM atomic, CRTC, color management, framebuffer, and vblank APIs.
- Runtime PM and Linux clock APIs.
- Mali-DP hardware abstraction from `malidp_hw.h`.
- Plane code sets `scaled_planes_mask` and per-plane rotation-memory requirements before CRTC check.

## Integration Points
- Called by the driver init path in `malidp_drv.c`.
- Uses hardware hooks for modeset, config mode, vblank IRQ mask, scaler clock calculation, and enhancer coefficients.
- Writeback connector changes are recognized through `malidp->mw_connector`.
- Atomic commit tail later consumes validated gamma, CTM, and scaler coefficients.

## Risks
- Rotation-memory allocation assumes DRM plane iteration order keeps `DE_VIDEO1` first when relevant.
- Scaling engine supports only one scaled plane; multiple scaled planes are rejected.
- Gamma accepts only a 4096-entry equal-R/G/B LUT and forces `mode_changed` for LUT updates.
- CTM conversion has tight Q3.12 range checks; overflow handling is easy to regress.

## Test/Build Signals
- Build signal is successful compilation with Mali-DP CRTC and plane code.
- Runtime signals include accepted/rejected atomic commits for scaling, rotation, gamma, CTM, and writeback-only connector toggles.
- Vblank enable/disable can be observed through DE IRQ masks and page-flip event delivery.
