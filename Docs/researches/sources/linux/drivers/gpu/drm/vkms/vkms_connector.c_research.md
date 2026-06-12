# Research: sources/linux/drivers/gpu/drm/vkms/vkms_connector.c

## Purpose
Implements the VKMS virtual DRM connector wrapper: detection, mode enumeration, encoder selection, connector initialization, and hotplug notification.

## Important APIs/Data Structures
Defines DRM connector funcs for detect, fill modes, reset, duplicate state, and destroy state; connector helper funcs for `get_modes` and `best_encoder`; public `vkms_connector_init` and `vkms_trigger_connector_hotplug`. Uses `struct vkms_connector`, `struct vkms_device`, and config connector status from `vkms_config.h`.

## Control Flow
Detect starts from the current connector status, then searches the live config for the matching wrapper pointer and uses its configured status if present. Mode enumeration adds default no-EDID modes up to VKMS max resolution and marks the default resolution preferred. Best encoder returns the first possible encoder. Initialization allocates a managed connector, initializes it as virtual, and adds helper funcs. Hotplug triggers a DRM KMS helper hotplug event.

## Dependencies
Depends on DRM atomic connector helpers, EDID/no-EDID mode helpers, managed allocation/init APIs, probe helpers, and VKMS config/status accessors.

## Integration Points
Connectors are created during VKMS output setup and referenced from config connector objects via internal pointers. Configfs status writes can call `vkms_trigger_connector_hotplug`, causing userspace to reprobe and `detect` to observe updated status.

## Risks
The configfs directory for a connector may be deleted while the DRM connector still exists, so detection deliberately falls back to the current DRM status if no config object maps to the wrapper. Best-encoder returns only the first possible encoder, which matches the simple virtual topology but is not a policy engine.

## Test/Build Signals
No runtime test was run. Expected signals are successful virtual connector registration, default modes including the preferred VKMS default resolution, and hotplug events after active configfs status changes.
