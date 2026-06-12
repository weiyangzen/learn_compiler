# Research: sources/linux/drivers/remoteproc/remoteproc_core.c

## Purpose
This file is the central implementation of the Linux remoteproc framework. It owns remote processor allocation, registration, boot, attach, shutdown, detach, crash recovery, resource-table handling, carveout/IOMMU management, subdevice sequencing, and global framework initialization. Platform drivers supply `struct rproc_ops`; this core turns those callbacks plus firmware resource tables into a managed `struct rproc` lifecycle.

## Important APIs/Data Structures
Key exported APIs include `rproc_alloc()`, `devm_rproc_alloc()`, `rproc_add()`, `devm_rproc_add()`, `rproc_del()`, `rproc_boot()`, `rproc_shutdown()`, `rproc_detach()`, `rproc_set_firmware()`, `rproc_report_crash()`, `rproc_da_to_va()`, `rproc_add_carveout()`, `rproc_mem_entry_init()`, `rproc_of_resm_mem_entry_init()`, `rproc_add_subdev()`, `rproc_remove_subdev()`, `rproc_get_by_phandle()`, and `rproc_get_by_child()`. Important state lives in `struct rproc`, including `state`, `power`, `lock`, resource lists, `notifyids`, `table_ptr`, `cached_table`, `clean_table`, `domain`, and firmware metadata. `struct rproc_mem_entry`, `struct rproc_vdev`, `struct rproc_vring`, `struct rproc_subdev`, and firmware resource structs are the main data contracts.

## Control Flow
`rproc_alloc()` creates the device, copies ops, installs default ELF/coredump callbacks, initializes lists/locks/IDR, and sets the initial offline state. `rproc_add()` validates state, adds the device, creates debugfs, optionally triggers async auto-boot, then exposes the instance in the global RCU list. `rproc_boot()` takes the lifecycle mutex, increments the power count, and either attaches to a detached processor or requests firmware and calls `rproc_fw_boot()`. Firmware boot sanity-checks the image, enables IOMMU, prepares hardware, parses firmware/resource tables, handles resources, allocates carveouts, loads segments, copies the cached resource table into device memory, starts the hardware, and starts subdevices. Shutdown and detach reverse the order: stop subdevices, reset resource-table pointers, stop/detach hardware, unprepare subdevices, clean resources, unprepare hardware, disable IOMMU, and free cached tables. Crash reporting queues work on `rproc_recovery_wq`, marks the state crashed, and triggers boot or attach recovery unless recovery is disabled.

## Dependencies
This file depends on firmware loading, DMA APIs, IOMMU APIs, OF/platform devices, IDA/IDR, RCU, workqueues, panic notifiers, virtio ring sizing, and the internal interfaces declared in `remoteproc_internal.h`. It directly calls the ELF loader and coredump defaults through ops populated by this file.

## Integration Points
Platform drivers enter through `rproc_alloc()`/`devm_rproc_alloc()` and `rproc_add()`/`devm_rproc_add()`, supply boot/reset/kick/address translation callbacks, and may pre-register carveouts or subdevices. `remoteproc_virtio.c` consumes vdev resource handling and vring allocation. `remoteproc_debugfs.c`, `remoteproc_sysfs.c`, and optional cdev support are initialized here. Panic notifiers allow platform `panic()` callbacks to run before kernel panic completion.

## Risks
Resource-table parsing and mutation are high-risk because firmware-controlled offsets, lengths, and names drive memory allocation and IOMMU mappings. Several resource formats are 32-bit, so high DMA/physical addresses are truncated with warnings. Lifetime correctness depends on balancing `power`, device references, RCU list membership, and cleanup after partial boot failures. Recovery has different paths for booted versus attached processors; misuse of `cached_table` or `clean_table` can corrupt a running external firmware's resource table. `rproc_del()` has an explicit TODO about `power > 1`.

## Test/Build Signals
The file exports many symbols used by platform drivers and is initialized with `subsys_initcall(remoteproc_init)` plus `module_exit(remoteproc_exit)`. Useful build signals are successful linkage of default ELF/coredump helpers and optional cdev stubs. Runtime signals include `remoteprocX` device creation, debugfs/sysfs nodes, firmware request logs, "remote processor ... is now up/attached", "stopped/detached", IOMMU fault logs, and crash/recovery logs.
