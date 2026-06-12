# Research: sources/linux/include/drm/drm_bridge_connector.h

## Purpose
This small header declares the helper used to create a DRM connector backed by an encoder's bridge chain. It is the glue for drivers that have bridges providing connector-like operations but do not want each bridge to create a connector manually.

## Important APIs/data structures
- `drm_bridge_connector_init(struct drm_device *drm, struct drm_encoder *encoder)` returns a `struct drm_connector *` for the bridge chain attached to the encoder.
- The header forward declares `drm_connector`, `drm_device`, and `drm_encoder`.

## Control flow
After bridges are attached to an encoder, a driver can call this initializer to create a connector that delegates detection, mode enumeration, EDID, HPD, and related behavior to the bridge chain. The returned connector is then registered through normal DRM connector paths.

## Dependencies
The implementation depends on bridge APIs from `drm_bridge.h`, connector APIs from `drm_connector.h`, and encoder bridge-chain state. This header itself keeps dependencies minimal through forward declarations.

## Integration points
It integrates encoder/bridge pipelines with KMS connector registration and is commonly used with `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, where individual bridges are asked not to instantiate their own connector.

## Risks
The encoder must already have a valid bridge chain, and the chain must advertise the operations needed by the connector. Misordered initialization can produce a connector with incomplete detect/mode behavior. Drivers still need to handle connector registration and cleanup correctly.

## Test/build signals
Build coverage comes from bridge-based display drivers. Runtime signals include connector creation, hotplug detection through bridges, EDID/mode enumeration, and successful connector registration for bridge-only pipelines.
