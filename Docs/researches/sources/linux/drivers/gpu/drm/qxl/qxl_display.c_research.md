# Research: sources/linux/drivers/gpu/drm/qxl/qxl_display.c

## Purpose
This file implements QXL modesetting, connectors, CRTCs, planes, framebuffer dirty handling, cursor commands, dumb-shadow layout handling, monitor configuration exchange, and mode configuration setup.

## Important APIs/data structures
- Client monitor helpers allocate and copy `qxl_monitors_config` from ROM with CRC validation.
- `qxl_crtc_update_monitors_config()` writes active head state and sends monitor config I/O.
- `qxl_framebuffer_surface_dirty()` routes dirty clips to `qxl_draw_dirty_fb()`.
- Primary and cursor plane helper callbacks prepare, update, disable, and clean up QXL BO-backed framebuffers.
- `qdev_crtc_init()`, `qdev_output_init()`, `qxl_create_monitors_object()`, `qxl_destroy_monitors_object()`, `qxl_modeset_init()`, and `qxl_modeset_fini()` form the exported display setup surface.

## Control flow
Modeset initialization creates mode config properties, monitor config storage, CRTCs, planes, connectors, and encoders for `qxl_num_crtc`. During atomic updates, primary planes ensure BOs are valid and possibly use a shadow BO for dumb multihead layouts. CRTC flush and enable/disable paths update host monitor config and vblank events. Cursor updates build cursor command releases and push them to the cursor ring.

## Dependencies
The file depends on DRM atomic helpers, framebuffer helpers, simple KMS concepts, vblank helpers, QXL command/release/image/object helpers, CRC32, and protocol structures from `qxl_dev.h`.

## Integration points
`qxl_drv.c` calls `qxl_modeset_init()` during PCI probe and `qxl_modeset_fini()` during release. IRQ work calls `qxl_display_read_client_monitors_config()` after host monitor changes. Drawing, command, object, release, and GEM code support framebuffer updates.

## Risks
Mode validation only checks framebuffer size against VRAM capacity, so host-side limits are guarded later by monitor config range checks. Dirty handling focuses on primary surfaces. Cursor paths reset the device before applying cursor state, which is a broad operation. Dumb-shadow geometry must keep per-head offsets coherent with primary BO selection.

## Test/build signals
Runtime signals include connector creation for the requested number of heads, accepted CVT and client monitor modes, successful monitor config I/O, working dirty updates, vblank events, and cursor updates. Build signals include availability of DRM atomic, vblank, GEM framebuffer, and QXL release APIs.
