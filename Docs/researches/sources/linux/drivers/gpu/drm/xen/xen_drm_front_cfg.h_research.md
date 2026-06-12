# Research: sources/linux/drivers/gpu/drm/xen/xen_drm_front_cfg.h

## Purpose
Declares the Xen DRM frontend configuration structures populated from XenStore.

## Important APIs/Data Structures
`XEN_DRM_FRONT_MAX_CRTCS` limits the frontend to four connectors/pipelines. `struct xen_drm_front_cfg_connector` stores width, height, and XenStore path. `struct xen_drm_front_cfg` stores the frontend backpointer, connector count, connector array, and `be_alloc` mode flag.

## Control Flow
There is no executable flow. The structures are written by `xen_drm_front_cfg_card()` and read by event-channel setup, DRM/KMS initialization, and buffer allocation code.

## Dependencies
The header depends on `<linux/types.h>` for `bool` and integer declarations. It references `struct xen_drm_front_info` through a pointer without including the full definition.

## Integration Points
This is the configuration contract shared by Xen frontend core, connector, KMS, and event-channel modules. It also encodes the maximum connector count used by the fixed pipeline array.

## Risks
The fixed four-CRTC limit constrains any backend configuration with more outputs. `xenstore_path` ownership comes from device-managed allocation in the cfg source, so it is tied to the Xenbus device lifetime.

## Test/Build Signals
Compile-time use validates array sizing and struct visibility. Runtime validation is indirect through successful XenStore scan and KMS pipeline creation.
