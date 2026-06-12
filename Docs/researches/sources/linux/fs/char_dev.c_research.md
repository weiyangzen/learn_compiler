# Research: sources/linux/fs/char_dev.c

## Purpose
This file implements the kernel character-device registration and dispatch layer. It reserves major/minor ranges, dynamically allocates majors, maps device numbers to `struct cdev`, installs the default character-device open trampoline, and provides helpers that combine `cdev` and `struct device` lifetime management.

## Important APIs/Data Structures
- `chrdevs[]` is a hash table of registered major/minor regions described by private `struct char_device_struct`.
- `cdev_map` is the `kobj_map` used to look up live `struct cdev` objects by `dev_t`.
- `register_chrdev_region()` and `alloc_chrdev_region()` reserve device-number ranges.
- `__register_chrdev()` reserves a range and allocates/adds a `cdev` for legacy users.
- `unregister_chrdev_region()` and `__unregister_chrdev()` undo registration.
- `cdev_init()`, `cdev_alloc()`, `cdev_add()`, `cdev_del()`, `cdev_put()`, `cdev_set_parent()`, `cdev_device_add()`, and `cdev_device_del()` are the core cdev lifecycle APIs.
- `def_chr_fops` contains the trampoline `.open = chrdev_open`.

## Control Flow
Range registration validates major/minor bounds, allocates a region record, locks `chrdevs_lock`, finds a dynamic major if requested, checks for overlapping ranges in the major bucket, and links the record. Multi-major registrations split the requested `dev_t` range at major boundaries and roll back on failure.

When a character special file is opened, `chrdev_open()` checks `inode->i_cdev` under `cdev_lock`. On first open it drops the spinlock, looks up the cdev in `cdev_map`, then rechecks and attaches the inode to the cdev list. It obtains the target file operations, replaces the file's operations, and invokes the driver's open method if present.

`cdev_add()` publishes a cdev in `cdev_map` and takes a parent kobject reference. `cdev_del()` unmaps it and drops the kobject. Release callbacks purge inode associations and free dynamic cdevs when appropriate. `chrdev_init()` creates `cdev_map` with a module-requesting base probe.

## Dependencies
The file depends on VFS inode/file operations, `kobj_map`, kobjects, modules, device core APIs, mutexes/spinlocks, procfs seq output for `/proc/devices`, major/minor number helpers, and request_module aliases.

## Integration Points
Driver subsystems reserve numbers and publish cdevs through the exported symbols. Device nodes opened through VFS initially use `def_chr_fops`, which redirects to the registered driver's operations. `cdev_device_add()` integrates cdev publication with `device_add()` for driver model objects.

## Risks
Publishing a cdev makes it immediately openable, including before later setup in callers if ordering is wrong. `cdev_device_add()` documents that even a later `device_add()` failure cannot guarantee userspace did not already open the cdev. Range overlap checks must stay exact across major boundaries. Open races depend on correct module and kobject reference pairing. `cdev_del()` prevents new opens but existing file operations remain callable.

## Test/Build Signals
Build signals include exported symbol users and procfs conditional compilation. Runtime tests should cover static and dynamic major allocation, range overlap rejection, multi-major rollback, open before/after `cdev_del()`, module autoload by char-major aliases, `cdev_device_add()` failure behavior, and `/proc/devices` output.
