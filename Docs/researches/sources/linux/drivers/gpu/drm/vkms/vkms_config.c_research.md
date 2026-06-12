# Research: sources/linux/drivers/gpu/drm/vkms/vkms_config.c

## Purpose
Implements the in-memory VKMS topology model: devices, planes, CRTCs, encoders, connectors, possible-link sets, validation, default topology creation, destruction, and debugfs reporting.

## Important APIs/Data Structures
Public APIs include `vkms_config_create`, `vkms_config_default_create`, `vkms_config_destroy`, `vkms_config_is_valid`, `vkms_config_register_debugfs`, create/destroy functions for plane/CRTC/encoder/connector, attach/detach helpers, and primary/cursor plane lookup. Data structures are defined in `vkms_config.h`: object lists are owned by `struct vkms_config`, while possible CRTCs/encoders are stored in xarrays.

## Control Flow
Creation initializes lists and duplicates the device name. Default creation builds one primary plane, one CRTC, optional overlays and cursor, one encoder, and one connector, wiring all required possible links. Destruction safely walks lists and tears down links. Validation checks object counts between 1 and 31, requires every plane to have a CRTC, every CRTC to have exactly one primary and at most one cursor, every encoder to have possible CRTCs and every CRTC to have an encoder, and every connector to have a possible encoder. Attach helpers reject cross-config links and duplicate links before allocating an xarray slot.

## Dependencies
Depends on Linux list/xarray/slab helpers, DRM connector/plane enums, DRM debugfs APIs, DRM logging, and KUnit visibility exports.

## Integration Points
Consumed by `vkms_drv.c` for default module creation, by `vkms_configfs.c` for user-created topologies, by `vkms_connector.c` for connector status, and by debugfs for introspection. Tests in `vkms_config_test.c` directly exercise exported helpers.

## Risks
The validation logic is the gate before configfs-created devices are instantiated; missed invariants can produce invalid DRM topology later. Destroy functions detach reverse links for CRTCs and encoders, but callers must not use stale internal object pointers after deletion. Xarray indices are allocation artifacts and not stable topology ids.

## Test/Build Signals
No KUnit run was executed. `vkms_config_test.c` covers creation, destruction, default combinations, validation failures, cross-config attach rejection, and iterator behavior.
