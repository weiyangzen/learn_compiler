# Research: sources/linux/drivers/gpu/drm/sti/sti_crtc.c

## Purpose
`sti_crtc.c` implements DRM CRTC behavior for STi mixers. It turns mixer objects into CRTCs, manages compositor and pixel clocks during modesets, applies plane enable/depth changes during atomic flush, and bridges VTG field notifications into DRM vblank handling.

## Important APIs/Data Structures
Important functions are `sti_crtc_init()`, `sti_crtc_is_main()`, and `sti_crtc_vblank_cb()`. The DRM helper hooks include `atomic_enable`, `atomic_disable`, `mode_set_nofb`, and `atomic_flush`. CRTC funcs provide atomic state management, page flip, late debugfs registration, and vblank enable/disable.

## Control Flow
`sti_crtc_mode_set()` selects main or aux compositor/pixel clocks from the mixer ID, enables the compositor clock, sets/enables the pixel clock, programs VTG timing, and configures mixer active area. `atomic_flush()` walks all DRM planes and, for planes marked updated, programs mixer z-order and enables the mixer layer; for disabling planes, it disables the mixer layer and moves the plane to disabled or flushing. HQVDP updates also commit/disable the associated VID block. Pending page-flip events are armed or sent under the DRM event lock. `sti_crtc_vblank_cb()` handles VTG top/bottom events, calls `drm_crtc_handle_vblank()`, and completes CRTC disable once non-cursor overlay planes are disabled.

## Dependencies
The file depends on DRM atomic helpers, vblank helpers, clock APIs, local compositor/mixer/plane/VID/VTG code, and `sti_private` from `sti_drv.h`.

## Integration Points
Compositor bind calls `sti_crtc_init()` with a mixer, primary plane, and cursor. VTG registration uses compositor `vtg_vblank_nb[]` and `vtg[]`. Plane implementations communicate with CRTC flush through `struct sti_plane.status`.

## Risks
Plane status transitions are shared across plane helpers, CRTC flush, and VTG callbacks, so missing a state transition can leave a plane flushing forever or keep a mixer from disabling. Clock enable failures unwind partially. VTG pointers must be valid before vblank is enabled.

## Test/Build Signals
Build coverage requires DRM atomic CRTC APIs and local mixer/plane/VTG symbols. Runtime signals include successful mode set, vblank events from VTG callbacks, page-flip event delivery, correct mixer layer enable/depth updates, and clean clock disable on CRTC teardown.
