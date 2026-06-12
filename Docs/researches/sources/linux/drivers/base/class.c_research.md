# Research: sources/linux/drivers/base/class.c

## Purpose
`class.c` implements the driver core's device-class abstraction. It registers classes under `/sys/class`, exposes class attributes, tracks devices that belong to a class, supports class interfaces that observe member devices, and provides compatibility symlink helpers for migrations from class-based to bus-based user-space layouts.

## Important APIs and Data Structures
- `struct subsys_private` is reused here as the internal backing object for `struct class`, holding the class kset object, class device klist, interface list, glue-directory kset, mutex, and lockdep key.
- Core lifecycle APIs: `class_register()`, `class_unregister()`, `class_create()`, `class_destroy()`, `class_is_registered()`.
- Sysfs helpers: `class_create_file_ns()`, `class_remove_file_ns()`, `show_class_attr_string()`.
- Device iteration helpers: `class_dev_iter_init()`, `class_dev_iter_next()`, `class_dev_iter_exit()`, `class_for_each_device()`, `class_find_device()`.
- Interface hooks: `class_interface_register()`, `class_interface_unregister()`.
- Compatibility helpers: `class_compat_register()`, `class_compat_unregister()`, `class_compat_create_link()`, `class_compat_remove_link()`.

## Control Flow
- Class registration starts in `class_register()`: validate namespace callbacks, allocate and initialize `subsys_private`, prepare the class kobject under `class_kset`, register the kset, then create any `class_groups`.
- `class_create()` is a convenience allocator around `class_register()`. It allocates a `struct class`, installs `class_create_release()` as the release method, and returns either the live class or an `ERR_PTR`.
- Class teardown in `class_unregister()` removes class groups, unregisters the underlying kset, and drops the class reference. `class_destroy()` is a thin wrapper for classes created by `class_create()`.
- Device membership is tracked through the class klist. `class_dev_iter_init()` snapshots iteration state over `sp->klist_devices`, `class_dev_iter_next()` filters optionally by `device_type`, and `class_dev_iter_exit()` releases the iterator and subsystem reference.
- `class_for_each_device()` and `class_find_device()` are higher-level wrappers over the iterator helpers; both validate that the class is already registered and then walk the current members.
- `class_interface_register()` adds an observer to `sp->interfaces` under `sp->mutex`. If the interface provides `add_dev`, it immediately replays across all existing class devices. `class_interface_unregister()` removes the interface and replays `remove_dev`.
- Compatibility support is intentionally simple: `class_compat_register()` creates a standalone kobject under `/sys/class`, and the create/remove link helpers add or remove per-device symlinks there.

## Dependencies
- This file depends on the shared driver-core internals in `"base.h"` for `subsys_private`, device-private conversions, and common reference handling.
- Sysfs and kobject code provide the publication machinery through `kset_register()`, `sysfs_create_file_ns()`, `sysfs_create_groups()`, and standard kobject release semantics.
- Device refcounting flows through `get_device()` and `put_device()` during class-list iteration.

## Integration Points
- Generic device registration in `core.c` consults the class subsystem to place devices into class lists and to create class symlinks; this file supplies the data structures and interface callbacks used there.
- User-space class views under `/sys/class/<name>` depend on successful `class_register()` and on the symlink handling performed during device add/remove.
- Subsystems such as block, net, or misc drivers can publish class attributes and use class interfaces to attach helper behavior to all class members.
- Compatibility helpers support transitional user-space layouts when a subsystem moves from class-centric enumeration to a more structured bus model.

## Risks
- Like `bus.c`, this file relies on deliberate long-lived `subsys_private` references. Interface registration keeps an extra reference until unregister, so teardown must balance temporary and retained references carefully.
- Namespace support is validated only for obvious mismatches (`ns_type` without `namespace` or vice versa). A class may still provide semantically wrong namespace behavior that only appears at runtime.
- Iteration and interface replay happen without preventing callback reentry into other class code. That is intentional, but it means callback authors must tolerate concurrent device-core activity.
- Compatibility symlinks are a transitional API; stale callers can accidentally preserve legacy user-space expectations longer than intended.

## Test and Build Signals
- Build-time signals are light: `classes_init()` must successfully create the top-level `class` kset at boot, and exported symbols are consumed broadly by class users.
- Runtime success is visible as `/sys/class/<name>` directories, class attributes, and per-device class links.
- Practical validation includes class iteration returning the expected devices, interface `add_dev`/`remove_dev` callbacks replaying on registration and teardown, and compatibility links appearing/disappearing correctly.
- There are no local selftests; regressions usually show up as missing class directories, broken symlinks, or warnings from callers trying to use an unregistered class.
