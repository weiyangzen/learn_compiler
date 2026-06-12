# Research: sources/linux/drivers/dax/device.c

## Purpose

This file is the classic device-dax driver. It exposes `dev_dax` instances as character devices that userspace can `mmap()` directly, handles page faults for aligned DAX mappings, and backs those mappings with `MEMORY_DEVICE_GENERIC` pgmaps.

## Important APIs/Data Structures

- Fault handling is implemented by `dev_dax_fault()`, `dev_dax_huge_fault()`, and the size-specific helpers `__dev_dax_pte_fault()`, `__dev_dax_pmd_fault()`, and `__dev_dax_pud_fault()`.
- Mapping validation is done by `__check_vma()` and `check_vma()`.
- Character-device behavior uses `dax_open()`, `dax_release()`, `dax_get_unmapped_area()`, `dax_mmap_prepare()`, and `dax_fops`.
- `dev_dax_probe()` performs the main bind work, and `struct dax_device_driver device_dax_driver` registers the driver with DAX bus type `DAXDRV_DEVICE_TYPE`.

## Control Flow

- On probe, the driver validates whether the pgmap is static or needs dynamic allocation, reserves each physical range, configures a `MEMORY_DEVICE_GENERIC` pgmap, and maps it with `devm_memremap_pages()`.
- It then initializes and adds the character device, marks the dax device alive with `run_dax()`, and registers a cleanup action that later calls `kill_dev_dax()`.
- Userspace access goes through `mmap_prepare`, which revalidates the VMA and installs `dax_vm_ops`. Faults translate file offsets to PFNs with `dax_pgoff_to_phys()` and insert page, PMD, or PUD mappings depending on alignment and fault size.

## Dependencies

- Generic DAX core from `dax-private.h` and `bus.h`.
- MM, pagemap, memremap, cdev, VMA, and fault-insertion helpers.

## Integration Points

- Binds `dev_dax` instances produced by `bus.c`, `pmem.c`, `hmem.c`, or `cxl.c`.
- Competes by driver type with `fsdev.c` and `kmem.c` depending on how a given devdax instance is intended to be used.

## Risks

- Alignment rules are strict and user-visible; any change in `__check_vma()` or huge-fault behavior can turn working mappings into `SIGBUS`.
- The driver depends on `kill_dev_dax()` and `dax_read_lock()` to avoid racing fault handlers against teardown, so liveness handling is subtle.
- Dynamic devices must clear pgmap state on kill to support later rebinding; regressions there would poison subsequent probes.

## Test/Build Signals

- Build signal: the module registers as a DAX bus driver and depends on the DAX core and MM helpers compiling together.
- Runtime signal: successful `/dev/daxN.M` opens, aligned shared mappings, and expected `SIGBUS` behavior for invalid ranges or alignments validate the driver.

