# Research: sources/linux/drivers/gpu/drm/drm_drv.c

## Purpose

This file implements the DRM core driver lifecycle: global DRM core initialization, DRM device allocation and reference management, minor-number allocation and registration, hot-unplug protection, pseudo-filesystem inode support for DRM mappings, device wedged uevents, cgroup memory-region registration, and the public register/unregister path that exposes DRM devices to userspace.

## Important APIs/Data Structures

Key exported APIs include `drm_put_dev()`, `drm_dev_enter()`, `drm_dev_exit()`, `drm_dev_unplug()`, `drm_dev_set_dma_dev()`, `drm_dev_wedged_event()`, `__devm_drm_dev_alloc()`, `__drm_dev_alloc()`, `drm_dev_alloc()`, `drm_dev_get()`, `drm_dev_put()`, `drmm_cgroup_register_region()`, `drm_dev_register()`, and `drm_dev_unregister()`.

Core data structures are `struct drm_device`, `struct drm_driver`, `struct drm_minor`, `struct xarray`, `struct inode`, `struct file_operations`, `struct dmem_cgroup_region`, and `struct drm_wedge_task_info`. Global state includes `drm_minors_xa` for primary/render minor lookup, `drm_core_init_complete` as a guard against pre-core driver initialization, `drm_unplug_srcu` for unplug critical sections, and the pseudo-fs state `drm_fs_cnt`/`drm_fs_mnt`.

Minor allocation uses `DRM_MINOR_LIMIT()` for legacy primary/render ranges and accel ranges, plus `DRM_EXTENDED_MINOR_LIMIT` for dynamic primary/render minors beyond the old 0-191 layout. `drm_stub_fops` is the initial DRM major file operation table that forwards open calls to the real driver fops after resolving the minor.

## Control Flow

Module load enters `drm_core_init()`, which initializes connector IDs and early memcpy support, creates sysfs/debugfs roots, registers the DRM major with `drm_stub_fops`, initializes accel and panic support, starts privacy-screen lookup, registers the RAS generic netlink family, and finally sets `drm_core_init_complete`. Module unload reverses this through `drm_core_exit()`.

Device construction flows through `__devm_drm_dev_alloc()` or `__drm_dev_alloc()`, which allocate a container, locate the embedded `struct drm_device`, and call `drm_dev_init()`. `drm_dev_init()` validates that the core is initialized and a parent exists, takes parent and DMA references, initializes lists and locks, allocates an anonymous inode from the DRM pseudo-fs, allocates accel or graphics minors according to driver features, initializes GEM when requested, records `dev->unique`, and initializes per-device debugfs state. Managed cleanup routes through `drm_dev_init_release()` and `drm_dev_release()`.

Minor setup starts with `drm_minor_alloc()`, which allocates a managed `struct drm_minor`, reserves an xarray index with a temporary `NULL` entry, registers a cleanup action, allocates the sysfs device, and stores it in the proper `dev->primary`, `dev->render`, or `dev->accel` slot. `drm_minor_register()` creates debugfs where applicable, calls `device_add()`, and replaces the `NULL` xarray entry with the live minor so open-time lookup can succeed. `drm_minor_unregister()` stores `NULL`, deletes the device, clears drvdata, and removes debugfs.

Publishing a device uses `drm_dev_register()`: optional global locking is taken, debugfs is registered, render/primary/accel minors are registered, the legacy `controlD*` sysfs symlink is created for modeset devices, `dev->registered` is set, deprecated driver `load()` may run, modeset objects are registered, panic and sysrq clients are enabled, and an initialization log is emitted. Error paths remove compatibility links, unregister minors, and optionally call `unload()`. Teardown through `drm_dev_unregister()` clears registration, unregisters sysrq, panic, clients, modeset objects, driver unload callback, compatibility links, minors, and per-device debugfs.

Open-time dispatch begins in `drm_stub_open()`. It acquires the `struct drm_minor` from the xarray under lock, takes a device reference, rejects unplugged devices, obtains the real driver fops, replaces the file fops, calls the driver's open method if present, and releases the minor/device reference.

Hot-unplug uses `drm_dev_enter()`/`drm_dev_exit()` around hardware access. `drm_dev_unplug()` sets `dev->unplugged`, waits for SRCU readers, unregisters the device, and invalidates CPU mappings through `unmap_mapping_range()`.

## Dependencies

The file depends on Linux core facilities for xarrays, krefs, devices, sysfs, debugfs, pseudo filesystems, anonymous inodes, SRCU, module init/exit, string formatting, slab allocation, cgroup device memory accounting, and char-device registration. DRM-local dependencies include accel core support, sysfs/debugfs helpers, GEM initialization, managed resource helpers, modeset registration, panic/sysrq/client support, connector ID allocation, color/mode object infrastructure, privacy-screen lookup, RAS netlink registration, and internal DRM headers.

It conditionally uses accel minor storage through `CONFIG_DRM_ACCEL`. Driver behavior is driven by `drm_core_check_feature()` feature bits such as `DRIVER_COMPUTE_ACCEL`, `DRIVER_RENDER`, `DRIVER_MODESET`, and `DRIVER_GEM`, plus optional driver callbacks including `load`, `unload`, `release`, and `fops`.

## Integration Points

This is the central bridge between DRM drivers and userspace-visible DRM nodes. Bus drivers normally allocate devices with `devm_drm_dev_alloc()`/`__devm_drm_dev_alloc()`, initialize modeset and memory subsystems, then call `drm_dev_register()`. Teardown code calls `drm_dev_unregister()` or `drm_dev_unplug()` before the final `drm_dev_put()` or devres cleanup.

The minor-management path integrates with sysfs through `drm_sysfs_minor_alloc()` and `device_add()`, with debugfs through minor and device registration helpers, with char-device open through `register_chrdev(DRM_MAJOR, "drm", &drm_stub_fops)`, and with accel devices through `accel_core_init()`, `accel_debugfs_register()`, and `accel_minors_xa`.

The pseudo-fs inode supports DRM mappings that need an address space even when there is no normal backing filesystem inode. Wedged-device reporting integrates with kernel uevents on the primary minor kobject. `drmm_cgroup_register_region()` integrates DRM memory regions with device-memory cgroups and ties unregister to DRM managed cleanup.

## Risks

Device lifetime is subtle: minors can outlive registration state, open files can hold references after unregister, and devres-managed hardware resources must not back userspace-visible state unless protected by `drm_dev_enter()`/`drm_dev_exit()`. Registering with the deprecated `driver->load` callback still exposes nodes before all initialization, which is explicitly documented as racy and requires global locking for affected drivers.

Minor registration has several rollback points; mismatched xarray, sysfs, or debugfs cleanup would leave stale nodes or failed opens. The compatibility `controlD*` sysfs symlink is legacy behavior but still observable by userspace. `drm_dev_wedged_event()` assumes a primary minor kobject when emitting the uevent, so compute-accel-only configurations or missing primary state deserve scrutiny if callers are added. Feature validation rejects drivers claiming both compute acceleration and graphics features, so incorrect feature flags prevent initialization.

Hot-unplug correctness depends on all hardware-touching paths using SRCU guards consistently. `drm_dev_unplug()` marks the device unplugged before normal shutdown helpers may run, so guarded disable paths can be skipped if driver teardown is structured poorly.

## Test/Build Signals

Build signals include successful compilation of the DRM core object that contains this file, availability of exported symbols used by drivers, and optional accel paths when `CONFIG_DRM_ACCEL` is enabled. Runtime initialization should log DRM core initialization and per-device `Initialized <driver>` messages after `drm_dev_register()`.

Functional signals include `/dev/dri/card*`, `/dev/dri/renderD*`, or accel nodes appearing according to driver features, corresponding sysfs devices and debugfs entries being created, successful open forwarding from `drm_stub_open()` to driver fops, clean disappearance of nodes after `drm_dev_unregister()`/`drm_dev_unplug()`, no remaining entries in `drm_minors_xa` at core exit, and valid uevents containing `WEDGED=` when `drm_dev_wedged_event()` is invoked.
