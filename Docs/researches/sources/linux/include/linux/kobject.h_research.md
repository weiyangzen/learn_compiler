# Research: sources/linux/include/linux/kobject.h

## Purpose
This header defines the generic kobject/kset infrastructure that underpins sysfs object representation, reference counting, namespace-aware ownership, and userspace uevents.

## Important APIs/Data Structures
`struct kobject` contains name, hierarchy links, kset/type pointers, sysfs node, `struct kref`, state bits, and optional delayed release work. `struct kobj_type` supplies release, sysfs ops, default groups, namespace, and ownership hooks.
`struct kset`, `struct kset_uevent_ops`, `struct kobj_uevent_env`, and `struct kobj_attribute` model grouped kobjects, uevent customization, uevent environment buffers, and sysfs attributes. APIs cover naming, init/add/delete, create, rename/move, get/put, path lookup, namespace/ownership, kset registration, uevents, and uevent variable assembly.

## Control Flow
Callers initialize a kobject with a type, set/add it under a parent, expose sysfs attributes, emit uevents, and release it through reference-counted `kobject_put()`. Ksets group objects and provide event filters/names/environment. Release must happen through the `kobj_type` destructor when the final reference drops.

## Dependencies
It depends on lists, sysfs, compiler/container helpers, spinlocks, krefs, kobject namespaces, waits, atomics, workqueues, UID/GID types, and optional uevent helper support.

## Integration Points
Kobjects integrate with sysfs/kernfs, driver core object hierarchies, namespace-aware sysfs exposure, global kernel/mm/hypervisor/power/firmware kobjects, and hotplug/uevent delivery.

## Risks
Reference-counting and release callbacks are the primary hazard: embedded objects must not be freed before kobject release. Uevent action strings are tightly controlled. Environment buffers have fixed limits. Renames/moves affect sysfs paths and userspace expectations.

## Test/Build Signals
Tests should cover init/add failure unwinding, get/put lifetime, sysfs attribute access, uevent environment limits, namespace/ownership hooks, kset lookup, and debug delayed release if configured.
