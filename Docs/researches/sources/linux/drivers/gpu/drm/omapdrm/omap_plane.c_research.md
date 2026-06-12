# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_plane.c

## Purpose
Implements OMAP DRM planes, including atomic state management, framebuffer pin/unpin, overlay assignment, DISPC overlay setup, z-order/alpha/blend/color properties, and dual-overlay handling for planes wider than one hardware overlay can scan out.

## Important APIs/data structures
- `struct omap_plane_state` extends `drm_plane_state` with `overlay` and optional `r_overlay`.
- `struct omap_plane` embeds `drm_plane` and stores the OMAP plane ID.
- Public APIs: `omap_plane_init()`, `omap_plane_install_properties()`, and `is_omap_plane_dual_overlay()`.
- Plane helper functions implement prepare/cleanup framebuffer, atomic check, update, and disable. Plane funcs implement state reset/duplicate, property get/set, print, destroy, and atomic update/disable delegation.

## Control flow
- `omap_plane_prepare_fb()` prepares GEM framebuffer state and pins the framebuffer; cleanup unpins it.
- Atomic check obtains OMAP global overlay state, validates scaling with DRM helpers, rejects off-screen placement and oversize dimensions, determines whether scaling caps or dual overlays are needed, validates rotation support, and assigns or reassigns hardware overlays when caps, format, or dual-overlay requirements change.
- Atomic update first disables any old overlay no longer present in global state, fills `omap_overlay_info` from DRM plane state and framebuffer scanout helper, programs the primary overlay through `dispc_ovl_setup()`, enables it, and optionally programs/enables the right overlay with z-order one higher.
- Atomic disable resets rotation/zpos defaults, updates old overlay state, and clears overlay pointers in the new state.
- Initialization queries supported DISPC formats, initializes a universal DRM plane, installs helper/property callbacks, creates zpos/alpha/blend/color properties, and returns the plane.

## Dependencies
Uses DRM atomic, blend, GEM atomic helper, FourCC, framebuffer, and print APIs. OMAP dependencies include framebuffer scanout/pin helpers, overlay APIs, CRTC timing/channel helpers, DMM/TILER rotation support checks, and DISPC overlay setup/capability/color-mode functions.

## Integration points
Plane objects are created by OMAP DRM device initialization and are attached to CRTCs through DRM. The overlay allocator in `omap_overlay.c` provides hardware resources. `omap_framebuffer_update_scanout()` bridges GEM/framebuffer layout to DISPC overlay info. CRTC code supplies timings and channel IDs used during hardware programming.

## Risks
Some hardware limits are only approximated during atomic check; final scaling validation is left to `dispc_ovl_setup()` during commit, so failures can occur late. Dual-overlay split logic depends on framebuffer scanout helper correctness and z-order adjacency. Overlay state is carried in duplicated plane state, so stale pointers must be released when visibility or caps change. `omap_plane_init()` returns `NULL` on create failure instead of an `ERR_PTR`, unlike its invalid-index path.

## Test/build signals
Build requires OMAP DRM, DISPC, and DRM atomic helpers. Runtime signals include atomic plane updates for primary and overlay planes, scaling/no-scaling transitions, format changes that force overlay reassignment, dual-overlay modes, rotation with DMM, zpos/alpha/blend properties, YUV color properties, and framebuffer pin/unpin balance.
