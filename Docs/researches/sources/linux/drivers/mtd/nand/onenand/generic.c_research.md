# Research: sources/linux/drivers/mtd/nand/onenand/generic.c

## Purpose

This file implements the generic platform-device glue driver for OneNAND flash. It maps the memory resource, wires optional platform data, scans the OneNAND chip, and registers the resulting MTD device and partitions.

## Important APIs/Data Structures

- `struct onenand_info` embeds `struct mtd_info` and `struct onenand_chip`.
- `generic_onenand_probe` performs allocation, memory-region reservation, ioremap, IRQ lookup, OneNAND scan, and MTD registration.
- `generic_onenand_remove` releases the MTD/OneNAND device and associated resources.
- `generic_onenand_driver` is a platform driver named `onenand-flash`.
- `struct onenand_platform_data` can provide `mmcontrol`, partition table, and partition count.

## Control Flow

- Probe allocates `onenand_info`, reserves the platform memory resource, maps it with `ioremap`, copies optional `mmcontrol`, requires IRQ 0, assigns MTD parent and private chip pointer, and calls `onenand_scan`.
- After a successful scan, probe registers the MTD device with platform-provided partitions if present and stores driver data.
- Error paths unwind in reverse order: unmap, release memory region, and free the info structure.
- Remove gets driver data, calls `onenand_release`, releases the memory region, unmaps the base, and frees the allocation.
- `module_platform_driver` registers module init/exit for the platform driver.

## Dependencies

- Depends on platform-device resources, IRQ lookup, MMIO mapping, MTD core, OneNAND core APIs, and MTD partition registration.
- Uses `<linux/mtd/onenand.h>` and `<linux/mtd/partitions.h>`.
- Platform data format is `struct onenand_platform_data`.

## Integration Points

- Platform devices must be named `onenand-flash` or otherwise match the driver alias.
- Board code supplies a memory resource and IRQ, and may supply partitions and `mmcontrol`.
- `mtd_device_register` exposes the scanned OneNAND chip to the broader MTD stack.

## Risks

- Probe assumes `pdev->resource` is valid and uses the first resource directly.
- IRQ absence aborts probe even if a board could theoretically poll.
- `platform_set_drvdata` is called after `mtd_device_register`; an unexpected registration-side callback would not yet find driver data.
- Resource management is manual rather than devm-based, so unwind ordering must stay correct.

## Test/Build Signals

- Build signal: `CONFIG_MTD_ONENAND_GENERIC` should build this platform driver and module alias `platform:onenand-flash`.
- Probe signal: valid memory resource, IRQ, and readable OneNAND device should lead to successful `onenand_scan` and `mtd_device_register`.
- Error signal: failed memory reservation, ioremap, IRQ lookup, scan, or registration should release all earlier resources.
- Remove signal: device removal should call `onenand_release`, unmap MMIO, release the memory region, and free driver state.
