# Research: sources/linux/drivers/gpu/drm/vkms/vkms_configfs.c

## Purpose
Exposes VKMS device topology construction through configfs. Users can create device directories, add planes/CRTCs/encoders/connectors, create symlink-based possible links, set attributes, and enable or disable a live VKMS device from the resulting config.

## Important APIs/Data Structures
Defines configfs wrapper structs for device, plane, CRTC, encoder, and connector. Each wraps a `config_group`, points to the parent `vkms_configfs_device`, and stores the corresponding `vkms_config_*` object. The device wrapper contains subgroup roots, a mutex, the `vkms_config`, and an `enabled` flag. Public module APIs are `vkms_configfs_register` and `vkms_configfs_unregister`.

## Control Flow
Creating a device directory allocates a config and default subgroups. Creating child groups allocates config objects while the device is disabled. Symlink allow/drop operations mutate xarray possible-link sets, rejecting wrong target types and active-device topology edits. Attribute stores set CRTC writeback, plane type, connector status, or device enabled. Enabling validates the config and calls `vkms_create`; disabling calls `vkms_destroy`. Releasing configfs items destroys the matching config objects and wrapper memory.

## Dependencies
Depends on Linux configfs, mutex/scoped guard helpers, slab allocation, VKMS config APIs, VKMS device create/destroy, and connector hotplug notification.

## Integration Points
Registered by `vkms_drv.c` module init and unregistered on exit. It is the dynamic-device front end for `vkms_config.c` and `vkms_create`. Connector status changes on enabled devices call `vkms_trigger_connector_hotplug`.

## Risks
Locking protects config mutation, but item release paths must avoid stale links and active topology edits. Topology objects cannot be edited while enabled, except connector status, so users must disable before structural changes. Device names matching the default device are rejected to avoid conflict. The static `is_configfs_registered` flag prevents duplicate unregister/register mistakes but must track registration errors correctly.

## Test/Build Signals
No runtime configfs test was run. Build coverage is through `vkms.o`; behavioral signals include configfs directory operations returning `-EBUSY`, `-EINVAL`, or successful hotplug on active connector status changes.
