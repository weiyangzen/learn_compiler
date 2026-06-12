# Research: sources/linux/scripts/gdb/linux/device.py

## Purpose
`device.py` registers GDB helpers for traversing Linux device model buses, classes, and device trees.

## Important APIs/data structures
- Cached types include `struct device_private`, `struct device`, `struct subsys_private`, `struct kobject`, `struct kset`, `struct bus_type`, `struct class`, and klist types.
- Iterators include `for_each_bus()`, `for_each_class()`, `bus_for_each_device()`, `class_for_each_device()`, and `device_for_each_child()`.
- Commands: `lx-device-list-bus`, `lx-device-list-class`, and `lx-device-list-tree`.
- Functions: `$lx_device_find_by_bus_name` and `$lx_device_find_by_class_name`.

## Control flow
The module walks global `bus_kset` and `class_kset`, converts kobjects/ksets to private subsystem structures, then walks klist nodes to devices. Listing commands either enumerate all groups or a named group. Tree listing recursively prints children from a supplied `struct device *`.

## Dependencies
It depends on GDB Python, `linux.utils.CachedType`, `container_of`, and `linux.lists.list_for_each_entry`.

## Integration points
It exposes debugger equivalents of sysfs/debugfs device hierarchy inspection without calling kernel functions.

## Risks
List corruption or stale pointers can stop traversal. Device names may come from `init_name` or kobject name, so partially initialized devices can be ambiguous. Commands require exact pointer type checks.

## Test/build signals
Signals include command/function registration, bus/class listings matching known devices, and recursive tree output for a valid device pointer.
