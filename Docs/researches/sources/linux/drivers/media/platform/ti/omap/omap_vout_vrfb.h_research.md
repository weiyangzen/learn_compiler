# Research: sources/linux/drivers/media/platform/ti/omap/omap_vout_vrfb.h

## Purpose
Declares the optional VRFB interface used by the OMAP video-output driver. When VRFB support is disabled at build time, it provides no-op inline stubs so the main driver can compile without conditional code around every call site.

## Important APIs/data structures
- Declares buffer lifecycle helpers: `omap_vout_setup_vrfb_bufs()`, `omap_vout_release_vrfb()`, and `omap_vout_free_vrfb_buffers()`.
- Declares streaming helpers: `omap_vout_vrfb_buffer_setup()`, `omap_vout_prepare_vrfb()`, and `omap_vout_calculate_vrfb_offset()`.
- Uses forward-referenced driver types such as `struct omap_vout_device`, `struct platform_device`, and `struct vb2_buffer` supplied by including contexts.

## Control flow
- With `CONFIG_VIDEO_OMAP2_VOUT_VRFB`, calls are linked to `omap_vout_vrfb.c`.
- Without that config, setup and prepare calls return success, release/free calls do nothing, and offset calculation becomes a no-op.
- The main vout driver can therefore call these helpers unconditionally once its own `rotation_type` checks decide whether VRFB behavior is relevant.

## Dependencies
Depends on compile-time `CONFIG_VIDEO_OMAP2_VOUT_VRFB`. Real implementations depend on OMAP VRFB and DMAengine, while the stub path has no runtime dependencies.

## Integration points
Included by `omap_vout.c` and implemented by `omap_vout_vrfb.c`. It is the boundary between generic V4L2/DSS output handling and hardware-specific rotated-buffer preparation.

## Risks
The stub implementation returns success even if a caller accidentally marks a device as VRFB-capable in a non-VRFB build, so rotation enablement must remain guarded by driver setup. The header relies on including files to have already declared the involved structures, making include ordering important.

## Test/build signals
Build both VRFB-enabled and VRFB-disabled configurations. In the disabled build, the main output driver should link without `omap_vout_vrfb.c`; in the enabled build, all prototypes should match the implementation and rotated streaming should exercise the real path.
