# Research: sources/linux/include/drm/drm_sysfs.h

## Purpose
`drm_sysfs.h` declares DRM sysfs registration and event helpers for DRM devices, connectors, and connector properties.

## Important APIs/Data Structures
The header declares `drm_class_device_register()`, `drm_class_device_unregister()`, `drm_sysfs_hotplug_event()`, `drm_sysfs_connector_hotplug_event()`, and `drm_sysfs_connector_property_event()`. It forward-declares DRM device, Linux device, connector, and property types.

## Control Flow
DRM code registers class devices with sysfs, unregisters them during teardown, and emits sysfs hotplug/property events when device or connector state changes.

## Dependencies
The header is lightweight and depends on external definitions for `struct device`, `struct drm_device`, `struct drm_connector`, and `struct drm_property`.

## Integration Points
It connects KMS hotplug and property changes to userspace-visible sysfs notifications and class device lifecycle management.

## Risks
Events emitted before registration or after unregister can be lost or target invalid devices. Connector property events must reference properties that are still valid and attached to the connector.

## Test/Build Signals
Tests should cover class-device register/unregister ordering, device-level and connector-level hotplug event emission, and connector property change notifications observed through userspace event mechanisms.
