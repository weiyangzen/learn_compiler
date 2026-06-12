# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-kms.c

## Purpose
This file initializes i.MX8 DC DRM/KMS mode configuration, CRTCs, bridge-backed encoders/connectors, vblank support, and polling.

## Important APIs/Data Structures
- `dc_kms_init()` configures mode limits, creates CRTCs/encoders/connectors, initializes vblank, resets mode config, and starts polling.
- `dc_kms_uninit()` tears down KMS polling.
- `dc_drm_mode_config_funcs` provides framebuffer creation and atomic check/commit hooks.
- `dc_kms_init_encoder_per_crtc()` attaches downstream DRM bridges for each display.

## Control Flow
KMS init initializes managed mode config, sets min/max dimensions and vblank parameters, initializes each CRTC, finds a bridge from the timing controller node, creates a simple encoder and bridge connector when a bridge exists, runs CRTC post-init IRQ setup, initializes vblank for both displays, resets mode state, and enables hotplug polling.

## Dependencies
- DRM atomic, bridge, bridge connector, mode config, GEM framebuffer, simple KMS, vblank, and probe helpers.
- OF graph bridge discovery.
- Local CRTC/display-engine structures.

## Integration Points
- Called by `dc-drv.c` after component bind and post-bind wiring.
- Uses `dc_crtc_init()` and `dc_crtc_post_init()` from `dc-crtc.c`.
- Downstream display pipeline integration is through DRM bridges under each timing controller node.

## Risks
- Missing bridge returns success for that CRTC, leaving it without a connector.
- Encoder possible CRTCs must match each CRTC mask for routing correctness.
- Mode dimensions are hard-coded to 60..8192.

## Test/Build Signals
- Initialization errors report CRTC, bridge, connector, and vblank setup failures.
- DRM device registration and connector enumeration validate KMS setup.
