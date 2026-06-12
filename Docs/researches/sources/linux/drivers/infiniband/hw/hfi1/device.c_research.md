# Research: sources/linux/drivers/infiniband/hw/hfi1/device.c

## Purpose

This file manages HFI1 character device number allocation, kernel/user device classes, device-node permissions, cdev registration, and cleanup for HFI1 device files.

## Important APIs/Data Structures

- `hfi1_devnode()` creates private `0600` device nodes for the main HFI1 class.
- `hfi1_user_devnode()` creates user-accessible `0666` nodes under the `hfi1_user` class.
- Static `class` and `user_class` objects define the kernel device classes.
- `hfi1_dev` stores the allocated major/minor region.
- Public functions are `hfi1_cdev_init()`, `hfi1_cdev_cleanup()`, `class_name()`, `dev_init()`, and `dev_cleanup()`.

## Control Flow

- `dev_init()` allocates a character-device region for `HFI1_NMINORS`, registers the private class, then registers the user-accessible class. Failures unwind already-registered state.
- `hfi1_cdev_init()` initializes a caller-provided `struct cdev`, sets ownership and parentage, adds it at the requested minor, and creates a device node in either class based on `user_accessible`.
- `hfi1_cdev_cleanup()` unregisters the device node and deletes the cdev if a device was created.
- `dev_cleanup()` unregisters both classes and releases the allocated character-device region.

## Dependencies

- Linux cdev, device class, filesystem, and kobject APIs.
- HFI1 constants and module ownership from `hfi.h`.
- Declarations in `device.h`.

## Integration Points

- File-operation owners in other HFI1 code call `hfi1_cdev_init()` to expose kernel and user device nodes.
- `debugfs.c` uses `class_name()` when naming per-device debugfs directories.
- Driver module initialization and exit call `dev_init()` and `dev_cleanup()` around device registration.

## Risks

- Permission split is security-sensitive: private nodes are `0600`, while user-accessible nodes are `0666`.
- Error unwinding must unregister classes and device regions in the reverse order to avoid stale device nodes or leaked majors.
- `hfi1_cdev_cleanup()` only calls `cdev_del()` if a device pointer exists; callers must maintain `devp` accurately.

## Test/Build Signals

- Build signal is successful compilation against current `struct class` and cdev APIs.
- Runtime signals include successful major allocation, class registration, expected `/dev` nodes with correct permissions, and clean removal on unload.
