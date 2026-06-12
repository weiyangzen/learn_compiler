# Research: sources/linux/drivers/gpu/drm/drm_sysfs.c

## Purpose

This file implements DRM sysfs class setup, minor-device sysfs allocation, connector sysfs devices and attributes, connector hotplug/property uevents, Type-C connector links, ACPI companion lookup for connectors, and class device registration helpers.

## Important APIs/Data Structures

The global `struct class *drm_class` is created by `drm_sysfs_init()`. Device types identify DRM minors and connectors. Connector sysfs attributes include `status`, `enabled`, `dpms`, `modes`, `connector_id`, and binary `edid`. Card devices may expose `boot_display` when the PCI device is primary.

Important APIs include `drm_sysfs_init()`, `drm_sysfs_destroy()`, `drm_sysfs_connector_add()`, `drm_sysfs_connector_add_late()`, `drm_sysfs_connector_remove_early()`, `drm_sysfs_connector_remove()`, `drm_sysfs_lease_event()`, `drm_sysfs_hotplug_event()`, `drm_sysfs_connector_hotplug_event()`, `drm_sysfs_connector_property_event()`, `drm_sysfs_minor_alloc()`, `drm_class_device_register()`, and `drm_class_device_unregister()`.

## Control Flow

Class init creates the `drm` class, adds the version attribute, sets the devnode callback to create `/dev/dri/<name>`, and registers the ACPI connector bus type when enabled. Connector add allocates a `struct device`, sets class/type/parent/groups/release/driver data, names it as `cardN-<connector>`, registers it, and optionally adds a Type-C component link. Late add creates the `ddc` sysfs link when a DDC adapter exists.

Writing connector `status` updates the force state, then calls the connector fill-modes callback under `mode_config.mutex` when forcing changed or a reprobe was requested. Hotplug and property events send `KOBJ_CHANGE` uevents on the primary device with environment variables such as `HOTPLUG`, `CONNECTOR`, and `PROPERTY`.

## Dependencies

The file depends on Linux device/class sysfs APIs, ACPI, component framework, I2C, PCI primary-video helpers, DRM connector/modes/property helpers, accel minor setup, and DRM internal minor/device structures.

## Integration Points

`drm_dev_register()` and connector registration paths use these helpers to publish devices and attributes. Probe helpers call the hotplug event APIs. Userspace reads connector status, modes, EDID, and receives uevents for hotplug and property changes.

## Risks

Sysfs force writes trigger probing while holding `mode_config.mutex`, so connector callbacks must obey locking expectations. Connector remove must undo Type-C and DDC links in the correct order. Event APIs assume the primary minor device exists. The `modes` attribute uses page-sized output and can truncate very long mode lists.

## Test/Build Signals

Runtime tests should verify `/sys/class/drm` version, minor devnodes under `/dev/dri`, connector device creation/removal, `ddc` and Type-C links, status force values, EDID reads, hotplug/property uevent environment, and boot-display visibility on primary PCI display devices.
