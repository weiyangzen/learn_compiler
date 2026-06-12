# Research: sources/linux/drivers/gpu/drm/vc4/vc4_crtc.c

## Purpose

`vc4_crtc.c` implements the VC4 PixelValve-facing DRM CRTC logic. In this hardware family, the PixelValve generates display timings, pulls pixels from an HVS FIFO/channel, and feeds one encoder at a time. The file therefore bridges DRM atomic CRTC state, HVS display-list/channel management, PixelValve register programming, vblank/page-flip event delivery, async primary-plane flips, and platform component binding for the different BCM2835/BCM2711/BCM2712 pixelvalves.

## Important APIs and Data Structures

- `struct vc4_crtc` is the private CRTC wrapper, carrying the platform device, PixelValve registers, debugfs regset, gamma LUTs, pending event, IRQ lock, current HVS display-list offset, and current HVS channel.
- `struct vc4_crtc_state` extends `drm_crtc_state` with the HVS display-list allocation node, assigned HVS channel, TV margins, HVS load estimate, and transient muxing state.
- `struct vc4_pv_data` and the exported `bcm2835_pv*`, `bcm2711_pv*`, and `bcm2712_pv*` constants describe per-PixelValve FIFO depth, pixels per clock, HVS output, available HVS channels, debugfs name, and compatible encoder types.
- Public helpers exported through `vc4_drv.h` include `vc4_get_crtc_encoder()`, `vc4_crtc_disable_at_boot()`, `vc4_crtc_atomic_check()`, `vc4_page_flip()`, `vc4_crtc_reset()`, `vc4_crtc_duplicate_state()`, `vc4_crtc_destroy_state()`, `vc4_crtc_handle_vblank()`, `vc4_crtc_send_vblank()`, `vc4_crtc_late_register()`, and `vc4_crtc_get_margins()`.
- The CRTC callbacks are collected in `vc4_crtc_funcs` and `vc4_crtc_helper_funcs`; platform registration is exposed as `vc4_crtc_driver`.

## Control Flow

Component bind allocates a `vc4_crtc`, retrieves `vc4_pv_data` from the OF match table, maps registers with `vc4_ioremap_regs()`, initializes a primary plane and DRM CRTC through `vc4_crtc_init()`, updates encoder `possible_crtcs` masks, disables PixelValve interrupts, clears stale vblank status, and requests the vblank IRQ. `__vc4_crtc_init()` exists for KUnit-oriented construction with caller-supplied planes and function tables.

Atomic check first delegates to `vc4_hvs_atomic_check()`, then derives an HVS load estimate from the adjusted mode and HDMI special cases. It also mirrors connector TV margins into `vc4_crtc_state`; margin changes force z-position/display-list updates so plane rectangles are regenerated.

Atomic enable turns on DRM vblank accounting, lets HVS begin the selected channel, calls optional encoder hooks, programs PixelValve timing registers in `vc4_crtc_config_pv()`, enables the PixelValve, and then enables video output. Atomic disable turns vblank off, disables `PV_VCONTROL_VIDEN`, waits for it to clear, applies a BCM2711 timing delay, invokes encoder post-disable hooks, resets the PixelValve FIFO, stops the HVS channel, and sends any pending vblank event.

Vblank IRQ handling reads and clears `PV_INT_VFP_START`, records a timestamp, calls DRM vblank handling, and completes page flips once the HVS latched display-list address matches the expected `current_dlist` or when feeding TXP. Async page flips allocate `vc4_async_flip_state`, retain framebuffers, install a reservation-fence callback when needed, update the primary plane framebuffer immediately, and complete after the fence signals.

## Dependencies

This file depends on DRM atomic helpers, vblank helpers, framebuffer DMA helpers, platform/component APIs, runtime PM, OF match data, VC4 register definitions, and KUnit test-failure guards around MMIO access. Internally it relies on HVS helpers (`vc4_hvs_atomic_*`, `vc4_hvs_stop_channel()`, underrun masking, FIFO frame counts), plane helpers (`vc4_plane_init()`, `vc4_plane_async_set_fb()`), encoder callbacks in `struct vc4_encoder`, HDMI private access for boot-time disable, and shared register macros from `vc4_regs.h`.

## Integration Points

- `vc4_drv.c` registers `vc4_crtc_driver` in the component driver list and calls `vc4_crtc_disable_at_boot()` for every CRTC after KMS load.
- Encoders advertise `vc4_encoder_type`; `vc4_set_crtc_possible_masks()` maps those types to PixelValve clock-select slots and DRM `possible_crtcs`.
- HVS atomic code assigns channels and display-list storage consumed here for enable, flush, scanout-position reporting, and page-flip completion.
- Debugfs integration uses `vc4_debugfs_add_regset32()` during late CRTC registration.
- GEM/BO lifetime interacts with async flips on VC4 Gen4 through `vc4_bo_inc_usecnt()` and `vc4_bo_dec_usecnt()`.

## Risks

Timing-sensitive hardware sequences dominate the risk surface. FIFO full-level constants include hardware-specific quirks, and the BCM2711 disable path contains an explicit delay to avoid stuck pixels. Page-flip events depend on current HVS display-list latch state under nested event and CRTC IRQ locks; incorrect locking or stale channel data can lose events or leak vblank references. Async flip cleanup has local FIXME comments because it hand-rolls prepare/cleanup semantics until generic async page flip support is available. Boot-time disable only handles selected compatible strings and assumes clock-select state for HDMI paths.

## Test and Build Signals

The file includes KUnit guard calls in MMIO macros, so unit tests should not accidentally touch live registers. Build coverage comes from the VC4 DRM driver and OF component registration for `vc4_crtc_driver`. Runtime signals include vblank IRQ delivery, debugfs PixelValve register dumps, successful atomic modesets, absence of page-flip timeouts, correct async flip fence completion, and successful boot handoff when firmware left HDMI PixelValves enabled.
