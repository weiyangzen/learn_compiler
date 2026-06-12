# Research: sources/linux/include/linux/kobject_ns.h

## Purpose
This header declares namespace support for kobjects, allowing sysfs/kobject operations to associate objects with namespace types such as network namespaces.

## Important APIs/Data Structures
`enum kobj_ns_type` defines namespace categories, currently none and network. `struct kobj_ns_type_operations` provides callbacks to grab the current namespace, get a namespace from a socket, initialize/drop namespace references, and test current mount permission. APIs include `kobj_ns_type_register()`, `kobj_ns_type_registered()`, `kobj_ns_current_may_mount()`, `kobj_ns_grab_current()`, and `kobj_ns_drop()`.

## Control Flow
Namespace providers register operations for a type. Kobject/sysfs code checks registration, grabs namespace references for new objects or mounts, and drops references when done.

## Dependencies
It depends on `struct ns_common`, `struct sock`, `struct kobject`, and namespace support in participating subsystems.

## Integration Points
It integrates kobject namespace hooks in `struct kobj_type` with sysfs mount visibility and network namespace-specific object exposure.

## Risks
Namespace reference callbacks must be balanced exactly. Incorrect mount permission checks can expose sysfs objects across namespace boundaries. The enum has a fixed count sentinel that consumers must respect.

## Test/Build Signals
Tests should cover namespace type registration, duplicate registration handling, current namespace grabbing/dropping, socket-derived namespace lookup, and sysfs visibility across namespace mounts.
