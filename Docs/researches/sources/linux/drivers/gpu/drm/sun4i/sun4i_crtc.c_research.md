# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_crtc.c

## Purpose
`sun4i_crtc.c` implements the DRM CRTC wrapper for an Allwinner TCON plus a `sunxi_engine`. It creates planes from the engine, wires atomic CRTC callbacks, drives TCON enable/mode programming, and manages vblank events.

## Important APIs/Data Structures
The public constructor is `sun4i_crtc_init()`. The private helper `sun4i_crtc_get_encoder()` finds the encoder currently attached to the CRTC. `sun4i_crtc_helper_funcs` contains atomic check, begin, flush, enable, disable, and `mode_set_nofb` callbacks. `sun4i_crtc_funcs` contains DRM CRTC operations including vblank enable/disable.

## Control Flow
Initialization allocates `struct sun4i_crtc`, stores the engine and TCON, asks the engine to create its layers, identifies primary/cursor planes, initializes the DRM CRTC, attaches helpers, sets the CRTC graph port to TCON output port 1, and updates overlay `possible_crtcs`. Atomic check delegates to `engine->ops->atomic_check`. Atomic begin captures pending vblank events and delegates engine begin. Atomic flush commits the engine and arms or sends vblank events. Enable/disable toggles the TCON status and vblank state. Mode setting programs the TCON and engine with the adjusted display mode.

## Dependencies
The file depends on DRM atomic and vblank helpers, OF graph, clock/regmap infrastructure indirectly through TCON/engine, and local headers `sun4i_backend.h`, `sun4i_drv.h`, `sunxi_engine.h`, and `sun4i_tcon.h`.

## Integration Points
TCON code calls `sun4i_crtc_init()` when binding display pipelines. The CRTC delegates composition policy to the engine and signal generation to TCON, keeping the DRM object as the coordination layer.

## Risks
The implementation assumes at most one active encoder per TCON, matching hardware mux behavior but not generic DRM theory. Event handling appears in both atomic begin and flush paths; ordering must align with DRM atomic helper expectations. `sunxi_engine_layers_init()` returning an error pointer is handled, but a NULL return from init is also possible on failure paths.

## Test/Build Signals
Build with `CONFIG_DRM_SUN4I` should compile this into the TCON composite. Runtime tests should verify modesets, page flips, vblank events, enable/disable transitions, and correct encoder/TCON selection in multi-pipeline device trees.
