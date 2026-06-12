# Research: sources/linux/drivers/infiniband/hw/hfi1/device.h

## Purpose

This header declares the HFI1 character device and class lifecycle API implemented by `device.c`.

## Important APIs/Data Structures

- `hfi1_cdev_init()` registers a caller-owned cdev and creates the matching device node.
- `hfi1_cdev_cleanup()` removes a device node and cdev.
- `class_name()` returns the base HFI1 class name.
- `dev_init()` and `dev_cleanup()` manage the global character-device region and classes.

## Control Flow

The header has no runtime flow. It lets initialization code call `dev_init()`, per-device code call `hfi1_cdev_init()`, teardown code call `hfi1_cdev_cleanup()`, and module exit call `dev_cleanup()`.

## Dependencies

- Uses kernel types `struct file_operations`, `struct cdev`, `struct device`, and `struct kobject` through including contexts.
- Pairs directly with `device.c`.

## Integration Points

- Included by code that creates HFI1 device files and by debugfs code that wants the class name.
- Abstracts the distinction between private and user-accessible device classes behind the `user_accessible` argument.

## Risks

- Callers must pass initialized storage for `struct cdev` and `struct device **` and must call cleanup on successful setup.
- The header intentionally does not encode permission policy; misuse of `user_accessible` in callers can expose privileged file operations.

## Test/Build Signals

- Build signal is successful type checking of all callers.
- Runtime signal is correct device-node creation and cleanup during HFI1 module/device lifecycle.
