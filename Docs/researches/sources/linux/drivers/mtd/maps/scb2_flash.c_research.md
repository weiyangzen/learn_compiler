# Research: sources/linux/drivers/mtd/maps/scb2_flash.c

## Purpose
This PCI map driver exposes the BIOS flash on Intel SCB2 boards using the ServerWorks CSB5 south bridge. The board wiring presents a 16-bit chip through a 1 MiB byte-wide window, so the driver fixes the discovered MTD geometry after CFI probing.

## Important APIs/Data Structures
`scb2_map` is the `map_info` for the fixed BIOS window at `SCB2_ADDR`. `scb2_mtd` stores the probed device, and `region_fail` records whether the reserved BIOS memory region could not be claimed. `scb2_fixup_mtd()` inspects `struct cfi_private` and rewrites size and erase-region geometry to account for discarded data lines and high address lines pulled up.

## Control Flow
`scb2_flash_probe()` enables CSB5 flash decoding through PCI config byte `CSB5_FCR`, attempts to reserve and ioremap the BIOS window, initializes the map, runs `do_map_probe("cfi_probe")`, applies `scb2_fixup_mtd()`, and registers the resulting MTD device. `scb2_flash_remove()` locks the whole flash, unregisters and destroys the MTD object, unmaps the window, and releases the memory region when it was successfully reserved.

## Dependencies
The file depends on PCI probing, ServerWorks PCI IDs, MTD CFI internals, simple map helpers, and generic MTD locking/registration APIs.

## Integration Points
The module registers a `pci_driver` matching the ServerWorks CSB5 device. It registers a raw MTD device without partitions, letting userspace or other MTD layers consume it directly.

## Risks
The geometry fixup is board-specific and assumes x16 async CFI. Incorrect CFI layout or a different board revision can lead to wrong erase regions. The driver continues after `request_mem_region()` failure because BIOS e820 often reserves the area, which weakens exclusive ownership.

## Test/Build Signals
Build requires PCI and MTD CFI/map support. Runtime success is visible through the chip-size printk and an MTD device for `SCB2 BIOS Flash`; failure paths log unsupported interface, probe failure, or ioremap failure.
