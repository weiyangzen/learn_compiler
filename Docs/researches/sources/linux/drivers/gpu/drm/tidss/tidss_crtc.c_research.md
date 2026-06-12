# Research: sources/linux/drivers/gpu/drm/tidss/tidss_crtc.c

## Purpose
This file implements the CRTC side of the TI Keystone Display SubSystem DRM driver. It manages videoport mode validation, atomic check/flush/enable/disable, plane layer positioning, page-flip event delivery, vblank enablement, CRTC state lifetime, color management setup, and IRQ callbacks.

## Important APIs/data structures
- `struct tidss_crtc` is the driver CRTC wrapper, with a DRM CRTC, hardware videoport id, pending vblank event, and framedone completion.
- `struct tidss_crtc_state` extends `drm_crtc_state` with `plane_pos_changed`, `bus_format`, and `bus_flags`.
- IRQ entry points are `tidss_crtc_vblank_irq()`, `tidss_crtc_framedone_irq()`, and `tidss_crtc_error_irq()`.
- Helper callbacks include `tidss_crtc_atomic_check()`, `tidss_crtc_atomic_flush()`, `tidss_crtc_atomic_enable()`, `tidss_crtc_atomic_disable()`, and `tidss_crtc_mode_valid()`.
- CRTC funcs include reset, destroy, atomic state duplicate/destroy, vblank enable/disable, atomic set_config, and page_flip.

## Control flow
Page-flip completion checks whether the DISPC GO bit is still busy under `event_lock`; if not, it sends the stored vblank event and drops the vblank reference. Atomic check validates the adjusted mode and bus settings through DISPC helpers. Atomic flush skips modesets, rejects stuck GO state, writes videoport setup, repositions planes, takes a vblank reference, sets GO, and transfers the state event to `tcrtc->event`. Atomic enable gets runtime PM, programs clock rate, enables clocks, sets up and prepares the videoport, turns vblank on, enables the videoport, and immediately sends any pending enable event. Atomic disable disables all overlay layers, disables the videoport, waits for framedone, unprepares, sends disable events, turns vblank off, disables the clock, and releases runtime PM.

## Dependencies
The file depends on DRM atomic/helper/vblank/GEM DMA/print APIs and TIDSS internals from `tidss_dispc.h`, `tidss_drv.h`, `tidss_irq.h`, and `tidss_plane.h`. DISPC helper calls perform the hardware-facing work for mode validation, bus checks, videoport setup, GO, clocks, overlay routing, and layer enablement.

## Integration points
`tidss_crtc_create()` is called by TIDSS KMS setup to allocate a CRTC for a hardware videoport and primary plane. The CRTC integrates with plane z-positioning through `tidss_crtc_position_planes()`, with IRQ handling through exported IRQ entry points, with runtime PM through `tidss_runtime_get/put()`, and with userspace events through DRM vblank/page-flip APIs.

## Risks
Event handling is tightly coupled to GO-bit timing and `event_lock`; races can leak vblank references or send events early/late. Atomic enable returns early on clock failures after runtime PM has been acquired, so callers rely on surrounding DRM paths and error handling to avoid resource imbalance. Disable waits up to 500 ms for framedone; hardware or IRQ failures can delay commits. Plane positioning assumes all affected planes have been inserted into the atomic state by higher-level TIDSS atomic checking.

## Test/build signals
There is no local KUnit suite in this file. Build signals come from compiling `tidss.o` under `CONFIG_DRM_TIDSS`; runtime signals include successful modesets, page flips, vblank events, framedone IRQs, and absence of sync-lost errors under layer reassignment.
