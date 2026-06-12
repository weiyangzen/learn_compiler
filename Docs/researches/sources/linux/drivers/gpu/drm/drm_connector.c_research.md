# Research: sources/linux/drivers/gpu/drm/drm_connector.c

## Purpose
`drm_connector.c` implements core DRM connector lifecycle, registration, standard connector properties, connector list iteration, hotplug/fwnode lookup, GETCONNECTOR/property ioctls, HDMI connector setup, privacy screen integration, and tiled-display group management. A connector represents a display sink and can be hotplugged, so this file emphasizes reference-counting and runtime visibility.

## Important APIs/Data Structures
- Lifecycle: `drm_connector_init()`, `drm_connector_dynamic_init()`, `drm_connector_init_with_ddc()`, `drmm_connector_init()`, `drmm_connector_hdmi_init()`, `drm_connector_cleanup()`.
- Registration: `drm_connector_register()`, `drm_connector_dynamic_register()`, `drm_connector_unregister()`, register/unregister-all helpers.
- Iteration: `drm_connector_list_iter_begin()`, `drm_connector_list_iter_next()`, `drm_connector_list_iter_end()`.
- Properties: standard property creation plus helpers for EDID, DP subconnector, content type, TV margins/modes, scaling, aspect ratio, colorspace, path, tile, link status, max bpc, HDR metadata, Broadcast RGB, VRR, panel orientation/type, and privacy screen.
- Ioctls/lookup: `drm_mode_getconnector()`, `drm_connector_property_set_ioctl()`, `drm_connector_find_by_fwnode()`, `drm_connector_oob_hotplug_event()`.
- Tiling: `drm_mode_create_tile_group()`, `drm_mode_get_tile_group()`, `drm_mode_put_tile_group()`.

## Control Flow
Initialization allocates connector IDs, type-local IDs, names, mutexes, mode lists, default state fields, command-line mode overrides, and default properties, then adds static connectors to the device list. Registration creates sysfs/debugfs interfaces, calls late hooks, registers the mode object, emits hotplug events, and adds the connector to the global fwnode lookup list. Unregistration removes global lookup, privacy notifiers, sysfs/debugfs nodes, and early hooks. GETCONNECTOR looks up the connector, optionally probes modes for DRM master, copies encoder IDs and modes to userspace, filters stereo/aspect modes, and returns properties under the connection mutex.

## Dependencies
The file depends on DRM auth/file/object/property/sysfs/EDID/encoder/panel/privacy-screen utilities, kernel IDA/IDR/list/kref/mutex primitives, firmware node handles, platform devices, and command-line video parsing.

## Integration Points
Drivers create connectors during KMS setup, attach encoders, attach optional properties, and provide connector callbacks for detection, fill_modes, DPMS, atomic state handling, registration hooks, and hotplug events. Debugfs and sysfs code call registration helpers, while EDID parsing and tiled-display handling update connector properties.

## Risks
Connectors are hotpluggable and reference-counted; iterator misuse can race with dynamic removal. Managed and unmanaged init have different destroy-hook rules. Many property helpers assume connector state has already been reset, especially max-bpc setup in HDMI init. GETCONNECTOR mutates temporary `expose_to_userspace` flags while holding the mode_config mutex and must clear them on all paths. Link status, privacy screen, and out-of-band hotplug paths require consistent connection locking and event emission.

## Test/Build Signals
Tests should cover static and dynamic connector init/register/unregister, cleanup after partial init failures, list iteration during removal, GETCONNECTOR two-pass mode copying, property creation/attachment defaults, HDMI init validation, fwnode lookup, OOB hotplug callback dispatch, privacy-screen notifier updates, and tile group refcount/IDR behavior.
