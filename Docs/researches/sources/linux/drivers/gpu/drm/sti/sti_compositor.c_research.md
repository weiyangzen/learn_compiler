# Research: sources/linux/drivers/gpu/drm/sti/sti_compositor.c

## Purpose
`sti_compositor.c` binds the STi compositor component into the DRM device. It discovers the fixed STiH407 compositor subdevices, maps the compositor register block, obtains clocks/resets/VTG handles, and creates the DRM mixers, VID block, GDP planes, cursor plane, and CRTCs.

## Important APIs/Data Structures
The central static table is `stih407_compositor_data`, a `sti_compositor_data` instance describing cursor, four GDPs, one VID/HQVDP, and two mixers with offsets under the compositor register map. Public API is `sti_compositor_debugfs_init()`. Component lifecycle uses `sti_compositor_bind()`, `sti_compositor_unbind()`, `component_add()`, and `component_del()`. Creation calls include `sti_vid_create()`, `sti_mixer_create()`, `sti_cursor_create()`, `sti_gdp_create()`, and `sti_crtc_init()`.

## Control Flow
Probe allocates `struct sti_compositor`, copies match data, maps registers, gets `compo_main`, `compo_aux`, `pix_main`, and `pix_aux` clocks, deasserts optional resets, resolves two `st,vtg` phandles, stores drvdata, then registers as a component. Bind first creates VID and mixer subdevices, then walks the descriptor list again to create planes and attach the first primary GDPs plus cursor to CRTC instances. It finally initializes DRM vblank with the number of CRTCs created.

## Dependencies
This file depends on Linux component, OF, clock, reset, and MMIO APIs; DRM device/print/vblank APIs; and local compositor, CRTC, cursor, GDP, mixer, plane, VID, and VTG interfaces.

## Integration Points
The DRM master in `sti_drv.c` calls component bind. The created compositor is saved in `sti_private->compo` for CRTC and plane code. VTG notifier callbacks are initialized to `sti_crtc_vblank_cb()`. Debugfs registration fans out to VID and mixer debugfs helpers.

## Risks
Creation errors inside the second descriptor loop log failures but continue, which can leave missing planes/CRTCs without a hard probe failure. The code assumes the OF match data exists via `BUG_ON()`. VTG phandle lookup is optional but later vblank paths expect valid VTG pointers.

## Test/Build Signals
Compile coverage requires the DRM STi driver with component, CRTC, cursor, GDP, VID, mixer, and VTG objects. Runtime signals are successful component bind, CRTC count in `drm_vblank_init()`, valid compositor clocks/resets, and debugfs entries appearing through CRTC late registration.
