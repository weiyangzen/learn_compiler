# Research: sources/linux/drivers/gpu/drm/gma500/psb_intel_drv.h

## Purpose
Defines shared display-layer types and declarations for GMA500 Intel-style outputs, connectors, CRTCs, I2C channels, and helper functions.

## Important APIs/Data Structures
Key definitions include output type constants, clone bit constants, `INTELFB_CONN_LIMIT`, `psb_intel_mode_device`, `gma_i2c_chan`, `gma_encoder`, `gma_connector`, `psb_intel_crtc_state`, and `gma_crtc`. It provides container helpers and prototypes for I2C, DDC, CRTC, SDVO, LVDS, Oaktrail LVDS, GMBUS, DP, and CDV sideband helpers.

## Control Flow
No executable flow exists. The header defines object composition: wrappers embed DRM base objects and carry GMA-specific metadata such as output type, clone masks, fixed panel modes, and saved CRTC state.

## Dependencies
Depends on Linux I2C, DRM CRTC/encoder/probe/vblank headers, and `gma_display.h`.

## Integration Points
Included by display implementation files, GMBUS/I2C files, and the central driver header. It is the shared ABI between connector/encoder creation, CRTC setup, DDC probing, and chip-specific display code.

## Risks
Several comments mark FIXME areas around output-private ownership and shared I2C storage. Many prototypes for different chip families in one header increase coupling.

## Test/Build Signals
Compile success validates type layout and prototypes across display files. Runtime validation is indirect through connector attachment, CRTC init, and output helper dispatch.
