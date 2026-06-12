# Research: sources/linux/drivers/soc/qcom/rmtfs_mem.c

## Purpose
`rmtfs_mem.c` exposes reserved Qualcomm Remote Filesystem memory to userspace as character devices under the `rmtfs` class. It supports read/write, mmap with write-combine attributes, sysfs attributes for physical address/size/client ID, optional guard-page trimming, and optional SCM memory permission assignment to remote VMIDs.

## Important APIs/Data Structures
`struct qcom_rmtfs_mem` embeds a `struct device` and `struct cdev`, plus the remapped base pointer, physical address, size, client ID, and current SCM permission mask. File operations are `qcom_rmtfs_mem_open()`, `read()`, `write()`, `release()`, and `mmap()`. Sysfs attributes are `phys_addr`, `size`, and `client_id`.

The module-level `qcom_rmtfs_mem_major` stores the allocated character-device major. `rmtfs_class` defines the device class.

## Control Flow
Module init registers the class, allocates a char-dev region, and registers the platform driver. Probe finds the reserved memory node, reads `qcom,client-id`, allocates and initializes `struct qcom_rmtfs_mem`, optionally removes first/last 4 KiB for guard pages, initializes the embedded device, memremaps the region write-combine, initializes the cdev, names it `qcom_rmtfs_mem<client_id>`, and calls `cdev_device_add()`.

If `qcom,vmid` is present, probe waits for SCM availability, builds an HLOS plus remote-VMID permission array, and calls `qcom_scm_assign_mem()` to share the region. Remove assigns memory back to HLOS if permissions were changed, deletes the cdev/device, and drops the device reference.

## Dependencies
The file depends on reserved-memory OF lookup, platform devices, character devices, device classes, user copy helpers, memremap, mmap/remap helpers, and Qualcomm SCM firmware APIs. It does not use the other listed qcom source files directly.

## Integration Points
Device-tree reserved memory and `qcom,client-id` define each exposed region. Userspace rmtfs daemons can open the character device, read/write the memory, or mmap it. SCM permission assignment integrates with secure firmware and optional `qcom,vmid` properties to share the physical region with remote subsystems.

## Risks
This driver intentionally exposes raw reserved memory to userspace, so correctness depends on device permissions and trusted consumers. Guard-page mode subtracts 8 KiB without an explicit size-underflow check; reserved regions must be large enough. Read/write bound adjustments use `*f_pos + count`, which can overflow in theory for extreme values, though file offsets are bounded by region size in normal use. SCM assignment failures unwind the cdev, but partial external effects should be considered. `client_id` is used as the minor number, so device-tree values must stay within the allocated range.

## Test/Build Signals
The module uses `module_init()`/`module_exit()` and an OF table for `"qcom,rmtfs-mem"`. Build coverage requires cdev, reserved memory, memremap, and QCOM SCM APIs. Runtime signals are `/dev`/sysfs class devices with correct attributes, successful mmap/read/write behavior, and successful SCM assignment when `qcom,vmid` is present. No in-file self-test exists.
