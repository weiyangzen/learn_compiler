# Research: sources/linux/include/linux/device/class.h

## Purpose
`device/class.h` declares the class-specific driver-model API, providing high-level groupings of devices by function rather than physical bus.

## Important APIs/data structures
`struct class` contains a name, default class and device groups, dev uevent/devnode callbacks, release callbacks, pre-shutdown hook, namespace operations, ownership callback, and default PM ops. `struct class_dev_iter` supports typed iteration over class devices. `struct class_attribute`, `struct class_attribute_string`, and attribute macros define class-level sysfs files. `struct class_interface` registers callbacks for devices entering or leaving a class.

APIs include class register/unregister/is-registered, compatibility link management, iterator init/next/exit, class for-each/find-device helpers, OF/fwnode/devt/name/ACPI lookup wrappers, class file create/remove, class interface register/unregister, and dynamic `class_create()`/`class_destroy()`.

## Control flow
A subsystem registers or creates a class, devices attach to it through `struct device`, and userspace sees class-oriented sysfs/devtmpfs representation. Class interfaces receive add/remove callbacks as matching devices appear or disappear.

## Dependencies
It depends on kobject, klist, PM, bus matching typedefs, namespace types, device/fwnode/OF/ACPI forward declarations, and sysfs attributes.

## Integration points
Classes integrate char/block/device subsystems, devtmpfs naming, sysfs class directories, namespace ownership, PM defaults, and device iteration independent of bus topology.

## Risks
Class release and device release callbacks must match allocation ownership. Class find helpers return referenced devices that callers must drop. Namespace and ownership callbacks affect sysfs visibility and permissions.

## Test/build signals
Build signal is class providers compiling with the class API. Runtime signals include class sysfs directories, device membership iteration, class interfaces firing, devnode creation, ownership/namespace behavior, and clean class destruction.
