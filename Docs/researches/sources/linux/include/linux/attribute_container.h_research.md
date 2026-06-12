# Research: sources/linux/include/linux/attribute_container.h

## Purpose

`attribute_container.h` declares a generic class attribute container facility. It lets code register containers that match devices, create or remove related class devices, and attach or detach sysfs attributes associated with those class devices.

## Important APIs and Data Structures

`struct attribute_container` is the key structure. It contains a global list node, a `klist` of contained class devices, an optional `struct class *`, an attribute group pointer, a legacy `struct device_attribute **attrs` list, a `match()` callback, and flags.

The main APIs are `attribute_container_register()`, `attribute_container_unregister()`, `attribute_container_create_device()`, `attribute_container_add_device()`, `attribute_container_remove_device()`, `attribute_container_device_trigger()`, `attribute_container_device_trigger_safe()`, attribute add/remove helpers, class-device add/delete helpers, and lookup helpers such as `attribute_container_find_class_device()`.

## Control Flow

Callers register an `attribute_container` with a match callback. When a device is created, added, removed, or triggered, the implementation walks matching containers and invokes caller-provided callbacks with the container, the original device, and the class device. The safe trigger variant accepts an undo callback so partial failures can be unwound.

The inline helpers `attribute_container_no_classdevs()` and `attribute_container_set_no_classdevs()` test and set `ATTRIBUTE_CONTAINER_NO_CLASSDEVS`, allowing a container to opt out of class-device creation while still participating in attribute management.

## Dependencies

The header depends on `<linux/list.h>` for `struct list_head` and `<linux/klist.h>` for `struct klist`. It forward declares `struct device` and references driver-core types such as `struct class`, `struct attribute_group`, and `struct device_attribute`.

The actual behavior depends on the implementation file that manages container registration, device matching, class-device lifetime, and sysfs attribute operations.

## Integration Points

This API integrates with the Linux driver core, class devices, and sysfs attribute publication. Subsystems that need per-device class-facing attributes can register an attribute container and rely on device lifecycle hooks to create, update, and remove matching class devices.

The lookup helpers bridge from class devices back to containers or original devices, which is important for sysfs callbacks that receive only a class-device context.

## Risks

The API is callback-heavy, so mismatched lifetime assumptions between original devices, class devices, and containers can cause dangling pointers. The `match()` function must be stable and must not depend on transient state without proper synchronization.

Attribute and class-device cleanup must mirror creation paths. Failing to call remove/delete helpers or mishandling the safe trigger undo path can leave stale sysfs state. The `ATTRIBUTE_CONTAINER_NO_CLASSDEVS` flag changes expected behavior, so callers must know whether callbacks will receive class devices.

## Test and Build Signals

Build signals include successful compilation of subsystems that register attribute containers and use device attributes. Runtime signals include class-device creation for matching devices, no creation for non-matches or no-classdev containers, correct sysfs attribute visibility, and clean removal without stale kobjects or reference leaks.

No build or test was run for this report; it is based on static inspection of the listed header.
