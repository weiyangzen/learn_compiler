# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_crtc.h

## Purpose
This header declares the OMAP CRTC interface used by the rest of the omapdrm driver and DSS manager bridge code.

## Important APIs/Data Structures
It forward-declares DRM, OMAP pipeline, DSS device, and `videomode` types, then exports helpers to get current timings/channel, initialize a CRTC, wait for pending atomic completion, handle error/vblank/framedone IRQs, and flush a CRTC for manual updates.

## Control Flow
There is no executable flow in the header. The declared functions support the lifecycle in which `omap_drv.c` creates CRTCs, output code calls manager operations implemented by `omap_crtc.c`, IRQ code reports display events, and framebuffer dirty handling requests flushes.

## Dependencies
The header depends only on Linux integer types and a forward declaration of `enum omap_channel`; concrete dependencies are kept in the implementation to avoid broad include coupling.

## Integration Points
`omap_drv.h` includes this header, making CRTC functions available to driver setup, output manager wrappers, framebuffer dirty paths, and IRQ handling code.

## Risks
Because the header exposes completion/IRQ entry points, callers must provide valid `drm_crtc` objects created by `omap_crtc_init()`. Channel/timing accessors return implementation-owned state and should not outlive the CRTC.

## Test/Build Signals
Build signals are successful compilation of users including `omap_drv.h` and `omap_crtc.h`. Runtime signals are covered by the CRTC implementation: working modesets, vblank/framedone IRQs, and flush completion.
