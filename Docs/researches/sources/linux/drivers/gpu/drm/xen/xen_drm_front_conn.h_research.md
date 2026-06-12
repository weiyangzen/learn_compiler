# Research: sources/linux/drivers/gpu/drm/xen/xen_drm_front_conn.h

## Purpose
Declares the Xen DRM frontend connector helper interface.

## Important APIs/Data Structures
The header forward declares `struct drm_connector` and `struct xen_drm_front_drm_info`. It exports `xen_drm_front_conn_init()` and `xen_drm_front_conn_get_formats()`.

## Control Flow
There is no control flow. KMS code calls the functions while constructing display pipelines and plane format lists.

## Dependencies
It depends on `<linux/types.h>` for `u32`. Full DRM definitions are deferred to the implementation or callers.

## Integration Points
This header connects the connector implementation to `xen_drm_front_kms.c`. It keeps virtual connector details out of the KMS source.

## Risks
Callers must provide a connector embedded in `struct xen_drm_front_drm_pipeline`, because the implementation recovers the pipeline with `container_of()`.

## Test/Build Signals
Build failures would indicate mismatched prototypes or missing `u32` visibility. Runtime behavior is verified through successful connector creation and mode probing.
