# Research: sources/linux/drivers/accel/drm_accel.c

## Purpose
- Implements the shared DRM accelerator core support: accel character-device class registration, minor lookup and open dispatch, and common debugfs setup for accelerator drivers.

## Important APIs/Data Structures
- Core entry points: `accel_core_init()`, `accel_core_exit()`, `accel_open()`, `accel_set_device_instance_params()`, `accel_debugfs_register()`.
- Open-dispatch helper: `accel_stub_open()`.
- Global registry: `accel_minors_xa`.
- Shared sysfs and device-class objects: `accel_class`, `accel_sysfs_device_minor`.

## Control Flow
- `accel_core_init()` registers the `accel` class and major number using a stub file-operations table.
- A stub open acquires the minor from `accel_minors_xa`, swaps in the driver-specific `fops`, and replays the open call against the real driver.
- `accel_open()` is the helper drivers actually use for their `.open`; it acquires the minor, increments `dev->open_count`, shares the anon-inode mapping, and calls `drm_open_helper()`.
- `accel_debugfs_register()` attaches a small common debugfs file set to the device’s accel minor.

## Dependencies
- Depends on DRM core minor management, file-open helpers, debugfs helpers, and global accel major definitions.
- Used by accelerator drivers such as AMD XDNA and HabanaLabs through their DRM driver `fops`.

## Integration Points
- Provides the common userspace entrypoint namespace under `/dev/accel/*`.
- Sits beneath individual accelerator drivers but above generic DRM core registration.

## Risks
- Stub-open indirection means mistakes in minor registration or `fops` replacement can break all accel devices uniformly.
- Shared `f_mapping` and open-count handling must stay aligned with DRM core expectations.

## Test/Build Signals
- Build signals: successful accel class and chrdev registration.
- Runtime signals: accelerator device nodes appear under `/dev/accel`, opens dispatch into driver-specific handlers, and the debugfs `name` file shows the expected metadata.
