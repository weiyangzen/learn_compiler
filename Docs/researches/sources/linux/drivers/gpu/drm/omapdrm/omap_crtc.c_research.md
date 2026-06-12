# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_crtc.c

## Purpose
This file implements OMAP DRM CRTC objects and the DSS manager callback layer. It handles atomic CRTC state, display enable/disable sequencing, vblank/framedone completion, manual DSI updates, gamma and CTM color programming, mode validation, legacy property mirroring, and CRTC initialization.

## Important APIs/Data Structures
`struct omap_crtc` wraps `struct drm_crtc` and stores the DSS pipeline, channel, current `videomode`, pending event state, delayed manual-update work, and optional framedone callback. `struct omap_crtc_state` extends `drm_crtc_state` with legacy `rotation`, `zpos`, and `manually_updated` shadow state. Public functions include `omap_crtc_timings()`, `omap_crtc_channel()`, `omap_crtc_wait_pending()`, `omap_crtc_dss_*()` manager functions, IRQ handlers, `omap_crtc_flush()`, and `omap_crtc_init()`.

## Control Flow
DSS output drivers call manager functions to set timings/config and enable or disable a channel. `omap_crtc_set_enabled()` handles manual-update displays, HDMI's special direct enable path, digit sync-lost suppression, and wait-for-vsync/framedone logic. Atomic enable gets DISPC runtime PM, enables vblank for automatic displays, and arms a completion event. Atomic flush applies gamma/CTM manager properties, starts a manual DSI update or DISPC GO operation, and arms the vblank event. Vblank/framedone IRQ handlers send pending events, clear pending state, put vblank references, and wake atomic waiters. Atomic disable sends leftover events, cancels manual work, waits for pending completion, disables vblank, and releases DISPC runtime PM.

## Dependencies
It depends on DRM atomic/helper/vblank/color APIs, `omap_drv.h`, DISPC manager APIs, OMAP IRQ wait/vblank helpers, DSI output hooks, and framebuffer dirty paths that call `omap_crtc_flush()`.

## Integration Points
`output.c` forwards DSS manager operations into this file. `omap_drv.c` creates CRTCs with `omap_crtc_init()` and waits for pending completion during atomic commit tails. `omap_irq` code calls error/vblank/framedone handlers. `omap_fb.c` dirty callbacks trigger manual updates through `omap_crtc_flush()`.

## Risks
Pending/event state is protected by DRM `event_lock`; mistakes can leak vblank references or hang atomic commits. Manual-update displays do not use normal vsync IRQ flow, so framedone callbacks and delayed work must be correct. HDMI bypasses the generic wait logic. The CTM conversion clamps S31.32 to signed S2.8 coefficients, potentially losing precision. Bandwidth validation is a rough single-plane estimate.

## Test/Build Signals
Build signals include compatibility with DRM atomic helper APIs. Runtime signals include atomic commits completing without 250 ms timeout warnings, vblank events delivered, manual DSI updates finishing, gamma/CTM changes visible, mode validation rejecting impossible timings/bandwidth, and no spurious digit sync-lost logs during enable.
