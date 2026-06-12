# Research: sources/linux/drivers/base/transport_class.c

## Purpose

`transport_class.c` implements generic transport classes on top of attribute containers. It lets a controller-facing subsystem attach transport-specific class devices and sysfs groups to otherwise generic devices without baking transport semantics into the core command layer.

## Important APIs/Data Structures

- `struct transport_class` is the public abstraction being registered/unregistered.
- `struct transport_container` and `struct attribute_container` are the per-class/per-HBA linkage points used to create and manage class devices.
- Exported APIs:
  - `transport_class_register()`
  - `transport_class_unregister()`
  - `anon_transport_class_register()`
  - `anon_transport_class_unregister()`
  - `transport_setup_device()`
  - `transport_add_device()`
  - `transport_configure_device()`
  - `transport_remove_device()`
  - `transport_destroy_device()`

## Control Flow

- Registration is simple for normal transport classes: `class_register()` and later `class_unregister()`.
- Anonymous transport classes additionally initialize an embedded attribute container, suppress class-device creation, register the container, and install dummy setup/remove callbacks for event-only use.
- `transport_setup_device()` triggers `attribute_container_add_device()`, which allocates and initializes transport class devices but does not yet expose them to userspace.
- `transport_add_device()` then triggers `transport_add_class_device()`, which adds the class device, optionally creates statistics/encryption sysfs groups, and rolls back on failure by removing the class device and invoking the transport’s remove callback.
- `transport_configure_device()` is an extra hook for late extraction/configuration after setup.
- `transport_remove_device()` removes sysfs visibility and transport callbacks, while `transport_destroy_device()` finally drops the class-device reference so memory can be reclaimed.

## Dependencies

- Built on the generic class and attribute-container infrastructure from `<linux/attribute_container.h>` and `<linux/transport_class.h>`.
- Uses device core references and sysfs group creation/removal.

## Integration Points

- Intended for HBA-like subsystems that need transport-specific user-visible state attached to generic devices.
- The optional `statistics` and `encryption` groups show how transport classes can extend class-device sysfs layout.
- Anonymous transport classes provide a lightweight event hook when persistent class devices are unnecessary.

## Risks

- The setup/add/remove/destroy split means callers must follow the intended sequence or risk leaked class devices or missing sysfs exposure.
- Failure handling in `transport_add_class_device()` is multi-step and must keep class-device and transport-callback state consistent.
- Anonymous classes intentionally behave differently during remove/destroy; mixing assumptions between anonymous and normal classes could cause leaks or double puts.

## Test/Build Signals

- Exported symbols are the primary build signal for external subsystem use.
- Runtime validation comes from correct creation/removal of transport class devices and their sysfs groups.
- No dedicated tests are listed here, so regressions are mainly caught by transport-using subsystems.
