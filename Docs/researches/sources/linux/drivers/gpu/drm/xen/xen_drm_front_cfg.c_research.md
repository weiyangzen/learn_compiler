# Research: sources/linux/drivers/gpu/drm/xen/xen_drm_front_cfg.c

## Purpose
Reads the XenStore display configuration for the Xen DRM frontend. It determines whether backend buffer allocation is enabled and discovers connector resolutions.

## Important APIs/Data Structures
The public API is `xen_drm_front_cfg_card()`. It fills `struct xen_drm_front_cfg`, especially `be_alloc`, `num_connectors`, and each `struct xen_drm_front_cfg_connector` with width, height, and XenStore path.

## Control Flow
`xen_drm_front_cfg_card()` reads the backend-allocation flag, then scans connector indices from zero up to the fixed connector array length. `cfg_connector()` constructs the connector path, parses a `widthxheight` resolution field, and stops scanning on missing or invalid data.

## Dependencies
The code depends on Xenbus reads/scans, display protocol field names from `xen/interface/io/displif.h`, device-managed string allocation, and DRM logging.

## Integration Points
The resulting configuration is consumed by event-channel publishing, KMS pipeline creation, and GEM/dbuf allocation policy. Connector XenStore paths are later used to publish ring references and event-channel ports.

## Risks
Connector scanning stops at the first invalid index, so sparse connector numbering is unsupported. A configuration with no valid connector returns `-ENODEV`. Bad resolution strings disable the connector by making width and height zero.

## Test/Build Signals
Build requires Xenbus and display protocol headers. Runtime logs report backend buffer support and connector resolutions, and failure logs identify missing connector configuration.
