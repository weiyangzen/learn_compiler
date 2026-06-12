# Research: sources/linux/drivers/gpu/drm/tiny/arcpgu.c

## Purpose
`arcpgu.c` implements a tiny DRM/KMS driver for the Synopsys ARC PGU display controller. It exposes one simple display pipe backed by DMA GEM framebuffers, programs ARC PGU timing registers, and either attaches a device-tree bridge or creates a virtual connector for simulation platforms.

## Important APIs/Data Structures
The central private object is `struct arcpgu_drm_private`, embedding `struct drm_device`, MMIO base, pixel clock, `drm_simple_display_pipe`, and an optional simulation connector. Hardware access is isolated through `arc_pgu_read()` and `arc_pgu_write()`. Display configuration uses `drm_simple_display_pipe_init()`, `drm_simple_display_pipe_attach_bridge()`, `drm_gem_fb_create`, `DRM_GEM_DMA_DRIVER_OPS`, and fbdev DMA helpers. Supported scanout formats are RGB565, XRGB8888, and ARGB8888, with RGB565 selected for client setup.

## Control Flow
`arcpgu_probe()` allocates the managed DRM device, calls `arcpgu_load()`, registers the DRM device, and starts a DRM client. `arcpgu_load()` gets the `pxlclk`, initializes mode config, maps MMIO, sets a 32-bit DMA mask, optionally initializes reserved memory, resolves a bridge through the OF graph, or creates a virtual connector. Atomic enable calls `arc_pgu_mode_set()`, enables the clock, and sets the enable bit. Atomic update writes the framebuffer DMA address into `ARCPGU_REG_BUF0_ADDR`. Disable turns off the clock and clears the enable bit.

## Dependencies
The driver depends on platform-device probing, device-tree graph bindings, optional reserved memory, the common DRM simple-KMS helpers, DMA GEM helpers, and a `pxlclk` clock provider. Bridge integration depends on `of_drm_find_and_get_bridge()`.

## Integration Points
Device-tree compatible string is `snps,arcpgu`. Output integrates either through a DRM bridge discovered from port 0 or through `DRM_MODE_CONNECTOR_VIRTUAL` when no encoder endpoint exists. Debugfs exposes a `clocks` node when `CONFIG_DEBUG_FS` is enabled.

## Risks
Clock accuracy is strict: mode validation permits only about +/-0.5 percent after `clk_round_rate()`. The DMA mask is fixed to 32 bits, so platforms with unsuitable memory placement can fail. The update path assumes a valid DMA GEM object in plane 0. Mode-config maximums are lower than the no-EDID virtual connector maximums, which can reject modes later in the atomic path.

## Test/Build Signals
Build coverage is controlled by the tiny DRM Kconfig/Makefile entry for ARC PGU, not in this file. Useful runtime signals are the `arc_pgu ID` probe log, successful bridge attach or simulation-connector log, DRM registration, debugfs clock readings, and visible scanout after framebuffer updates.
