# Research: sources/linux/drivers/char/misc.c

## Purpose
Provides the shared infrastructure for Linux misc character devices: minor allocation, `/proc/misc` enumeration, top-level major open dispatch, device-model registration, and deregistration.

## Important APIs/Data Structures
- `misc_register()` / `misc_deregister()`: exported registration API used by misc drivers across the tree.
- `misc_open()`: major-level open handler that finds the registered `miscdevice`, swaps in its real `file_operations`, and optionally invokes that device's `.open`.
- `misc_list`: global linked list of registered misc devices.
- `misc_minors_ida`: allocator for fixed and dynamic misc minors.
- `misc_class`: class used for node creation and optional `nodename` / mode handling.
- `misc_seq_ops`: `/proc/misc` iterator implementation.

## Control Flow
- `misc_init()` creates `/proc/misc`, registers the `misc` class, and registers the misc major with `misc_fops`.
- `misc_register()` validates the requested minor, allocates or reserves it with the IDA, creates the device node, and pushes the device onto `misc_list`.
- `misc_open()` looks up the matching minor under `misc_mtx`, optionally auto-loads fixed-minor modules with `request_module()`, stores the `miscdevice` in `file->private_data`, replaces file operations, and then calls the device-specific `.open`.
- `misc_deregister()` removes the list entry, destroys the device node, and returns the minor to the allocator.

## Dependencies
- Depends on the driver core for `device_create_with_groups()` and class registration.
- Uses IDA for minor management, `seq_file` for `/proc/misc`, and `request_module()` for fixed-minor autoload.
- Serialized by the global `misc_mtx`.

## Integration Points
- Every misc driver in this subset that calls `misc_register()` depends on this file's lifetime and minor-allocation semantics (`nvram.c`, `nwbutton.c`, `nwflash.c`, `powernv-op-panel.c`, `ps3flash.c`, `sonypi.c`, `tlclk.c`, `toshiba.c`).
- `misc_open()` establishes the convention that `file->private_data` points to the `struct miscdevice` before a device-specific `.open`.

## Risks
- Registration correctness depends on proper cleanup when node creation fails; leaked minors would permanently fragment the namespace.
- The list front-insertion policy intentionally allows later registrations to override earlier defaults for the same minor lookup order.
- Fixed-minor and dynamic-minor ranges have different semantics; mistakes here are user-visible ABI regressions.

## Test/Build Signals
- Initialized by `subsys_initcall(misc_init)`.
- Covered directly by `misc_minor_kunit.c`, which probes static and dynamic ranges, duplicate handling, leakage on registration errors, and openability of created nodes.
- Exported symbols (`misc_register`, `misc_deregister`) are a strong build-time dependency for many char and platform drivers.
