# Research: sources/linux/drivers/mtd/devices/ms02-nv.c

## Purpose
This driver exposes DEC MS02-NV battery-backed NVRAM modules on supported MIPS DECstation/DECsystem machines as `MTD_RAM` devices. It probes known physical slot addresses, hides firmware-reserved diagnostic space, and registers the remaining page-aligned user RAM through the MTD core.

## Important APIs/Data Structures
- `ms02nv_read()` and `ms02nv_write()` implement direct memory-backed MTD I/O with `memcpy()`.
- `ms02nv_probe_one()` validates a module by reading the firmware magic and diagnostic size fields.
- `ms02nv_init_one()` allocates `mtd_info`, `ms02nv_private`, and resource descriptors, then registers the MTD device.
- `root_ms02nv_mtd` is a simple linked list head used for cleanup.
- The `ms02nv_private` fields from `ms02-nv.h` hold physical/virtual address metadata and child resource handles.

## Control Flow
Module initialization first checks the machine type and bank-stride bit, then iterates the fixed `ms02nv_addrs` table. Each candidate reserves the 8 MiB slot resource, probes the magic/status words with bus-error-safe access, creates resources for diagnostic RAM, user RAM, and CSR, computes the page-aligned exposed range, and calls `mtd_device_register()`. Exit walks `root_ms02nv_mtd`, unregistering each device and releasing resources in reverse order.

## Dependencies
- Linux MTD core, resource management, module/init, and slab APIs.
- MIPS DEC platform headers for machine IDs, slot registers, CKSEG1 mapping, and protected accesses.
- Local constants and private state from `ms02-nv.h`.

## Integration Points
- Registers one MTD device per detected MS02-NV module.
- Claims child `iomem_resource` regions so `/proc/iomem` reflects the module layout.
- Depends on DEC firmware-populated diagnostic fields to distinguish real hardware and size it.

## Risks
- The read/write callbacks do not perform range checks; they rely on MTD core validation.
- Module discovery depends on legacy firmware status and fixed slot address assumptions.
- The battery/valid-data bits are documented in the header but this source does not manage them, so data retention policy remains firmware/hardware dependent.
- Error paths are manual and resource-heavy, making unwind ordering important.

## Test/Build Signals
- Build requires the DEC/MIPS platform headers and MTD core.
- Runtime success is visible through `mtd_device_register()` success and the `mtd%d: DEC MS02-NV NVRAM...` log.
- Probe failure returns `-ENODEV` when no valid magic is found or the machine type is unsupported.
