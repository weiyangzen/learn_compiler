# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_crtc.h

## Purpose
`sun4i_crtc.h` declares the CRTC state wrapper and constructor for the sun4i DRM pipeline.

## Important APIs/Data Structures
`struct sun4i_crtc` embeds `struct drm_crtc`, stores one pending vblank event pointer, and keeps references to the active `struct sunxi_engine` and `struct sun4i_tcon`. `drm_crtc_to_sun4i_crtc()` converts a generic DRM CRTC pointer back to the sun4i wrapper. `sun4i_crtc_init()` creates and initializes the CRTC for a DRM device, engine, and TCON.

## Control Flow
The TCON or pipeline bind path calls `sun4i_crtc_init()`, then DRM atomic callbacks in `sun4i_crtc.c` use the wrapper to reach the engine and TCON for checks, commits, modesets, and vblank control.

## Dependencies
The header depends on DRM CRTC types and local forward declarations for `sunxi_engine` and `sun4i_tcon` supplied by including files.

## Integration Points
This header is used where a CRTC must bridge generic DRM state to sun4i-specific engine/TCON control. The embedded CRTC layout is required by `container_of()` conversion.

## Risks
The pending event pointer is a low-level synchronization field; incorrect ownership would cause duplicate or lost vblank events. The structure assumes one engine and one TCON per CRTC.

## Test/Build Signals
Compile-time validation comes from TCON/CRTC code using `sun4i_crtc_init()` and `drm_crtc_to_sun4i_crtc()`. Runtime validation is successful CRTC creation and reliable vblank event delivery.
