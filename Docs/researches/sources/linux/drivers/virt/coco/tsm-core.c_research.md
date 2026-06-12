# Research: sources/linux/drivers/virt/coco/tsm-core.c

## Purpose
Implements the TSM class-device core used to represent Trusted Security Manager devices and optionally register PCI TSM operations.

## Important APIs/Data Structures
Exports `tsm_register()`, `tsm_unregister()`, and provides `find_tsm_dev()`. Important structures are `struct tsm_dev`, the static `tsm_class`, and ID allocator `tsm_ida`. Optional PCI integration uses `struct pci_tsm_ops` and `pci_tsm_register()`/`pci_tsm_unregister()`.

## Control Flow
Module init registers class `tsm`. `tsm_register()` allocates a `tsm_dev`, allocates an ID, initializes a class device named `tsm%d`, adds it, then registers optional PCI TSM operations and emits a change uevent. `tsm_unregister()` unregisters PCI TSM if present and unregisters the device. Release frees the ID and allocation.

## Dependencies
Depends on Linux device core, class registration, IDA, cleanup helpers, `linux/tsm.h`, and optional PCI TSM helpers from `linux/pci-tsm.h`.

## Integration Points
PCI or platform drivers that expose TSM devices can call `tsm_register()` with a parent device and PCI operations. Userspace observes devices under the `tsm` class and gets a uevent after PCI TSM operations become available.

## Risks
Partial registration must correctly unwind through `device_unregister()` and cleanup-managed references. `find_tsm_dev()` returns a device with a reference from `class_find_device()`, so callers must follow the ownership contract implied by TSM helpers.

## Test/Build Signals
Build when `CONFIG_TSM` is enabled. Runtime validation should cover class init/exit, multiple device ID allocation, PCI registration failure unwinds, `find_tsm_dev()` lookup, and unregister release paths.
