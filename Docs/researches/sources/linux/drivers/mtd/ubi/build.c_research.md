# Research: sources/linux/drivers/mtd/ubi/build.c

## Purpose
`build.c` owns UBI module/class initialization and the construction/destruction of `struct ubi_device` instances on top of MTD devices. It registers the global UBI class, the `/dev/ubi_ctrl` misc control device, dynamic character-device ranges for each attached UBI device, sysfs attributes, debugfs per-device state, ubiblock support, MTD notifiers, and optional fastmap defaults.

## Important APIs and Data Structures
- `struct mtd_dev_param` stores parsed `mtd=` boot/module parameters: MTD selector, UBI number, VID header offset, bad-eraseblock limit, fastmap enablement, and fastmap pool reservation request.
- Global device state is held in `ubi_devices[UBI_MAX_DEVICES]`, protected by `ubi_devices_lock` for lookup/refcount/dead-state changes and `ubi_devices_mutex` for serialized attach/detach.
- `ubi_attach_mtd_dev()` is the main attach API used by module parameters, device-tree MTD notifications, and the control character device.
- `ubi_detach_mtd_dev()` tears down an attached UBI device and is the matching detach API.
- `ubi_get_device()`, `ubi_put_device()`, `ubi_get_by_major()`, and `ubi_major2num()` provide reference-safe lookup helpers for other UBI front ends.
- `ubi_volume_notify()`, `ubi_notify_all()`, and `ubi_enumerate_volumes()` bridge UBI volume lifecycle changes into the blocking notifier chain.
- `uif_init()` and `uif_close()` manage the UBI character device and per-volume character devices.
- `io_init()` derives the physical geometry UBI will use: PEB/LEB sizes, VID header offset, data offset, min/max I/O size, bad-block allowance, and read-only mode decisions.

## Control Flow
Module initialization starts in `ubi_init()`. It validates EC/VID header sizes with `BUILD_BUG_ON()`, registers the UBI class and control misc device, creates the wear-leveling entry slab cache, initializes debugfs and ubiblock, registers the MTD notifier, and, for module builds, immediately processes configured `mtd=` parameters through `ubi_init_attach()`. Built-in builds defer parameter attachment to the `late_initcall()` `ubi_init_attach()` path.

Attach begins with selection and validation: `ubi_attach_mtd_dev()` rejects unsupported MLC NAND, zero erase size devices, duplicate UBI numbers, and exhausted UBI slots. It allocates and initializes `struct ubi_device`, sets fastmap pool defaults when enabled, initializes synchronization primitives, calls `io_init()`, allocates PEB and fastmap buffers, and calls `ubi_attach()` to scan or fast-attach media. After optional autoresize, it registers the user interface, debugfs, and background thread, then publishes the device in `ubi_devices[]` and emits add notifications for all volumes.

Detach reverses the process. `ubi_detach_mtd_dev()` obtains a reference, refuses busy devices unless forced, marks the device dead, sends shutdown/removal notifications, optionally writes a fastmap, stops background work, removes debugfs and character devices, closes wear-leveling, frees internal volumes and buffers, drops the MTD reference, and releases the device object.

Parameter parsing is handled by `ubi_mtd_param_parse()`: it splits comma-separated fields, parses byte suffixes with `bytes_str_to_int()`, stores defaults, and appends a new `mtd_dev_param` entry for later attach.

## Dependencies
This file depends on core Linux driver infrastructure (`class_register`, `misc_register`, `cdev_device_add`, sysfs attributes), MTD APIs (`get_mtd_device`, `get_mtd_device_nm`, `mtd_max_bad_blocks`, `register_mtd_user`), kernel threads, module parameters, and device tree matching. It calls into the rest of UBI for attach scanning, volume management, wear-leveling, debugfs, ubiblock, and fastmap.

## Integration Points
- `cdev.c` consumes `ubi_cdev_operations`, `ubi_vol_cdev_operations`, `ubi_ctrl_cdev_operations`, `ubi_major2num()`, `ubi_get_by_major()`, attach, and detach.
- `debug.c` is initialized globally by `ubi_debugfs_init()` and per device by `ubi_debugfs_init_dev()`.
- Fastmap is triggered from volume notifications and detach through `ubi_update_fastmap()`.
- Volume notifiers are used by gluebi, ubiblock, and other consumers that need volume lifecycle events.
- Device-tree MTD nodes compatible with `"linux,ubi"` auto-attach through `ubi_notify_add()`.

## Risks
- Attach/detach correctness depends on strict lock ordering between `ubi_devices_mutex`, `ubi_devices_lock`, per-device mutexes, and background-thread shutdown.
- Publishing `ubi_devices[ubi_num]` only near the end of attach avoids partial visibility, but failures after media attach require complete unwinding.
- Geometry decisions in `io_init()` are safety-critical; invalid VID offsets, non-power-of-two I/O sizes, or shared EC/VID I/O units force errors or read-only mode.
- Fastmap settings are conditional on build config and module parameters; incorrect `disable_fm` or reserved-pool handling can change attach performance and free-PEB accounting.
- The source contains an apparent duplicated documentation opener before `bytes_str_to_int()`, worth checking in a compile pass.

## Test/Build Signals
- Compile signals should cover `CONFIG_MTD_UBI_FASTMAP`, `CONFIG_MTD_UBI_MODULE`, built-in late attach, and non-fastmap builds.
- Runtime attach tests should exercise `mtd=` parsing by number, name, and character-device path; explicit and automatic UBI numbers; bad VID offsets; MLC NAND rejection; read-only MTD attach; and autoresize volumes.
- Detach tests should include busy-volume refusal, forced detach, fastmap update on detach, and notifier delivery order.
- Sysfs checks should verify `/sys/class/ubi/version` and per-device attributes such as `eraseblock_size`, `avail_eraseblocks`, `ro_mode`, and `mtd_num`.
