# Research: sources/linux/drivers/gpu/drm/armada/armada_crtc.c

## Purpose
Implements Armada LCD CRTC component support: register programming, mode validation/fixup, vblank/IRQ handling, atomic CRTC callbacks, gamma LUT programming, hardware cursor support, clock selection, CRTC creation, and LCD platform-driver registration.

## Important APIs/Data Structures
- `armada_drm_crtc_create()` maps MMIO, initializes registers, requests IRQs, creates primary/overlay planes, and registers a DRM CRTC.
- `armada_drm_crtc_update_regs()` applies queued masked register writes.
- `armada_crtc_helper_funcs` and `armada_crtc_funcs` provide DRM CRTC operations.
- `armada_crtc_select_clock()` chooses a clock/divider within variant tolerances.
- `struct armada_regs` queues register updates for atomic flush and frame-done application.

## Control Flow
LCD platform devices bind as DRM components. Binding discovers resources, IRQ, variant data, and OF port, then calls CRTC creation. Mode validation rejects unsupported scan modes and interlace on variants without the advanced SPU register. Mode fixup computes CRTC timing info and tests the clock. Mode programming queues timing, porch, polarity, SCLK, and interlace registers, then applies them under `irq_lock`. Atomic begin updates gamma and resets the register queue; atomic flush either applies immediately for modesets or defers register writes to `DUMB_FRAMEDONE`. IRQ handling acknowledges status, reports underruns, handles vblank, alternates interlaced timing registers, applies deferred updates/cursor changes on frame-done, and sends pending vblank events.

## Dependencies
- DRM atomic, CRTC, vblank, print, and probe-helper APIs.
- Linux component, platform, OF, property, clock, and IRQ APIs.
- Local framebuffer, GEM, hardware, plane, trace, and variant headers.

## Integration Points
- `armada_drv.c` registers the master and uses `armada_lcd_platform_driver`.
- `armada_510.c` supplies variant clock and enable/disable operations.
- Primary plane initialization comes from `armada_plane.c`; overlay creation comes from `armada_overlay.c`.
- Debugfs registration calls `armada_drm_crtc_debugfs_init()` from the CRTC late-register hook.
- Cursor updates use GEM objects and the object `update` callback for pwrite-triggered reloads.

## Risks
- Interlaced modes require per-frame register reprogramming on the correct interrupt; mistakes cause jitter or wrong field timing.
- Atomic non-modeset updates are deferred to frame-done; event delivery depends on `update_pending` and vblank references.
- Hardware cursor uses SRAM layout and size limits of 64x32 or 32x64; buffer validation and reload timing are sensitive.
- IRQ enable state is protected by `irq_lock`; missed locking can race interrupt masks and deferred updates.

## Test/Build Signals
- Build requires the local plane, overlay, hardware, trace, and variant objects.
- Runtime signals include CRTC creation, vblank events, underrun logs, accepted interlaced modes on SPU-advanced hardware, gamma LUT size validation, and cursor set/move behavior.
- Debugfs `armada-regs` can confirm register state and manual masked writes.
