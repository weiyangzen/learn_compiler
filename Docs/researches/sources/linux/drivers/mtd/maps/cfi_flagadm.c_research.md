# Research: sources/linux/drivers/mtd/maps/cfi_flagadm.c

## Purpose
`cfi_flagadm.c` is a fixed-board CFI flash map for the Flaga digital module.

## Important APIs/Data Structures
`flagadm_map` describes a 4 MiB, 16-bit flash window. `flagadm_parts` defines four fixed partitions: bootloader, kernel image, initial ramdisk image, and persistent storage. `mymtd` stores the probed MTD.

## Control Flow
Module init maps physical address `0x40000000`, initializes the simple map methods, probes with `cfi_probe`, and registers the fixed partition table. Cleanup unregisters the MTD, destroys the map, and unmaps the window.

## Dependencies
The file depends on PPC 8xx hardware configuration from Kconfig, CFI probe support, MTD partitions, MMIO mapping, and `simple_map_init()`.

## Integration Points
It presents board flash directly to the MTD core as a partitioned CFI device. Partition names and offsets are hard-coded rather than supplied by firmware or command line.

## Risks
The fixed physical address, size, and partition layout must match the board exactly. Failed `mtd_device_register()` is not checked in the success path. Misuse on other hardware could map unrelated memory.

## Test/Build Signals
Build is gated by `CONFIG_MTD_CFI_FLAGADM`. Runtime messages show map size/address and successful initialization; failures are `ioremap` or missing CFI probe.
