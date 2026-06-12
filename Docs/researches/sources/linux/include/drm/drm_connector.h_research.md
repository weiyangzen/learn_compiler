# Research: sources/linux/include/drm/drm_connector.h

## Purpose
This header defines the DRM connector abstraction: a user-visible output endpoint with detection status, modes, EDID-derived display information, atomic state, properties, HDMI/audio/CEC support, privacy screen state, tiling metadata, registration lifetime, and helper APIs. It is one of the main KMS interfaces between display hardware, bridge/encoder pipelines, and userspace.

## Important APIs/data structures
- Enums define connector force modes, connection status, registration state, subpixel order, TV modes, link status, panel orientation, HDMI broadcast RGB, privacy screen status, colorspace, output color format, and bus flags.
- Sink capability structs include SCDC/scrambling, HDMI DSC, HDMI info, monitor/luminance range, AMD VSDB data, and `struct drm_display_info`.
- `struct drm_connector_state` is the mutable atomic connector state with CRTC binding, best encoder, link status, commit pointer, TV state, content/scaling/protection/color/HDR/max-bpc/privacy fields, writeback job, and HDMI computed state.
- HDMI support includes infoframe containers, connector HDMI state, audio funcs/state, HDMI funcs, and CEC funcs/state.
- `struct drm_connector_funcs` defines lifecycle, detect, fill modes, legacy property, registration, destroy, atomic duplicate/destroy/set/get/print, out-of-band hotplug, and debugfs callbacks.
- `struct drm_connector` stores the KMS object, sysfs/fwnode data, list nodes, type/index/capability flags, modes, status, display info, properties, EDID and overrides, possible encoders, ELD/audio latency, DDC, debugfs, current atomic state, tile metadata, HDMI/audio/CEC state, and cleanup node.
- APIs initialize/register/unregister/cleanup connectors, attach encoders/properties, set EDID/path/tile/link/VRR/orientation/privacy/max-bpc properties, manage tile groups, iterate connectors, and query names/status.

## Control flow
Drivers initialize a connector, attach encoders and properties, optionally register it with sysfs/userspace, and fill modes through detect/EDID/probe helpers. Userspace reads connector state and submits atomic property changes. Atomic code duplicates connector state, decodes properties, validates in check callbacks, then commits CRTC routing, content protection, HDMI infoframes, color/HDR state, writeback jobs, and privacy screen requests. Hotplug and unregister paths update status and restrict future modesets.

## Dependencies
The header includes Linux list/llist/ctype/HDMI/notifier support, DRM mode object/util/property headers, and UAPI `drm_mode.h`. It references DRM devices, CRTCs, encoders, panels, modes, properties, EDID, privacy screens, HDMI codec types, I2C adapters, fwnodes, debugfs dentries, and writeback jobs.

## Integration points
Connectors are linked to encoders through `possible_encoders` and current/best encoder fields, to bridges through bridge connector helpers, to atomic state through `drm_connector_state`, to userspace through KMS object properties and sysfs, to EDID parsing through `drm_display_info`, and to audio/CEC through HDMI/ELD/codec structures.

## Risks
Connector lifetime is subtle: unregistered connectors permit only disabling transitions, and list iteration requires `drm_connector_list_iter` or explicit references. EDID blobs must be updated only through the documented helpers. Atomic drivers must fill `best_encoder` or userspace GETCONNECTOR/GETENCODER results can be wrong. Property setters must not validate incomplete atomic state; validation belongs in check callbacks. HDMI infoframes are shared with audio paths and need locking.

## Test/build signals
Build coverage is broad across all KMS drivers. Runtime signals include connector registration/unregistration, hotplug and polling, EDID parsing, mode list filtering, atomic connector property tests, HDMI infoframe/audio/CEC operation, privacy screen property updates, tiled display handling, lease/object lookup, and connector iterator lock/reference correctness.
