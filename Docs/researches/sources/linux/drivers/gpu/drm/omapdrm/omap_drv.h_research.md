# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_drv.h

## Purpose
This header is the main internal omapdrm include. It pulls together DSS and DRM dependencies, local subsystem headers, debug macros, module naming, pipeline/global-state/private-driver structures, debugfs declaration, and global atomic state helper prototypes.

## Important APIs/Data Structures
Key structures are `struct omap_drm_pipeline`, mapping a CRTC/encoder/connector to an `omap_dss_device`; `struct omap_global_state`, tracking hardware overlay to plane assignments in atomic state; and `struct omap_drm_private`, the driver-wide object containing DRM device, DSS/DISPC pointers, connected pipelines, planes, overlays, global private object, workqueue, GEM object list, DMM/usergart state, zorder property, IRQ wait state, bandwidth limit, and fbdev pointer. Public prototypes are `omap_debugfs_init()`, `omap_get_global_state()`, and `omap_get_existing_global_state()`.

## Control Flow
The header has no executable flow, but its private structures define how the driver is assembled: pipelines are discovered from DSS outputs, overlays and planes are tracked globally, IRQ waits are maintained in the private struct, and GEM objects are listed under `list_lock`.

## Dependencies
It includes Linux module/types/workqueue headers, `dss/omapdss.h`, `dss/dss.h`, DRM atomic/GEM/UAPI headers, and local CRTC/encoder/framebuffer/GEM/IRQ/plane/overlay headers.

## Integration Points
Almost every omapdrm implementation file includes this header to access private state, logging macros, pipeline data, and local APIs. `omap_drv.c` owns the structures declared here; CRTC, encoder, framebuffer, debugfs, and fbdev code consume them.

## Risks
This is an internal coupling point. Changes to `struct omap_drm_private` or pipeline sizing affect many users and fixed-size arrays assume at most eight pipes/planes/overlays/channels. Debug macros compile verbose logs away with `if (0)`, so runtime tracing depends on `DBG`.

## Test/Build Signals
Build signals are broad because all omapdrm files depend on this header. Runtime signals are indirect: successful driver init, pipeline creation, GEM tracking, IRQ handling, fbdev/debugfs use, and atomic overlay assignment.
