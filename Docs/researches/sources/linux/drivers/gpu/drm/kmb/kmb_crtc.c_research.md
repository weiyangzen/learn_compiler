# Research: sources/linux/drivers/gpu/drm/kmb/kmb_crtc.c

## Purpose
This file implements the Keem Bay DRM CRTC, including vblank control, mode programming for the LCD timing generator, atomic enable/disable/begin/flush hooks, mode validation, and CRTC setup.

## Important APIs/Data Structures
`struct kmb_crtc_timing` holds porch/sync values used for LCD timing registers. `kmb_crtc_funcs` provides DRM CRTC callbacks, and `kmb_crtc_helper_funcs` provides atomic helper callbacks. Public `kmb_setup_crtc` creates planes and initializes the CRTC.

## Control Flow
Vblank enable clears and enables vertical-compare interrupts; disable clears and masks them. Atomic enable prepares the LCD clock, calls mode programming, and turns vblank on. Mode programming calls `kmb_dsi_mode_set`, masks interrupts, writes hardcoded timing values and active dimensions to LCD registers, triggers timing generation, enables LCD control, and restores interrupt enables. Atomic disable disables planes, turns off vblank, and disables the LCD clock. Atomic flush re-enables vertical compare and arms or sends pending page-flip events. Mode validation accepts only fixed 1920x1080-ish, 59-60 Hz modes with sufficient vertical front porch.

## Dependencies
It depends on DRM atomic helpers, CRTC/vblank helpers, clock APIs, and local KMB LCD/DSI/plane headers.

## Integration Points
`kmb_drv.c` calls `kmb_setup_crtc` from mode-config setup. `kmb_plane.c` supplies the primary plane. `kmb_dsi.c` is invoked during mode set to configure MIPI output.

## Risks
Timing values are partly hardcoded rather than derived from the DRM mode, despite logging the mode values. Mode validation checks `mode->vdisplay < KMB_CRTC_MAX_HEIGHT` and width similarly, effectively requiring at least 1920x1080. Clock handling overlaps with display clock enabling in probe, so imbalance must be watched.

## Test/Build Signals
Build validates DRM helper use. Runtime signals include accepted 1080p modes, vblank interrupts, successful page flip events, LCD timing generation, and DSI output initialization during modeset.
