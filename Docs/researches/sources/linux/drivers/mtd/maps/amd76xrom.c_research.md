# Research: sources/linux/drivers/mtd/maps/amd76xrom.c

## Purpose
`amd76xrom.c` maps BIOS flash attached to AMD76x/AMD8111 southbridge ROM windows as MTD devices.

## Important APIs/Data Structures
`struct amd76xrom_window` tracks the global window mapping, resource, PCI device, and discovered maps. `struct amd76xrom_map_info` holds one probed chip map, MTD, resource, and generated name. The `win_size_bits` module parameter can override BIOS ROM-window size bits.

## Control Flow
Module init scans a PCI ID table with `pci_get_device()` and calls `amd76xrom_init_one()`. Probe configures the ROM window size register, determines the physical top-of-address-space window, reserves and ioremaps it, enables writes, then probes every 64 KiB from the safe starting point using descending bank widths and `cfi_probe`/`jedec_probe`. Found chips are resource-registered, adjusted so the full window remains visible, and registered as MTD devices. Cleanup disables writes, unregisters MTDs, destroys maps, releases resources, unmaps, and drops the PCI reference.

## Dependencies
The driver depends on PCI config access, x86 high-memory firmware windows, simple MTD map helpers, CFI/Jedec probe infrastructure, and resource management.

## Integration Points
It exposes detected BIOS ROM chips through `mtd_device_register()` without partitions. MTD chip drivers receive a `map_info` over the firmware window.

## Risks
The driver intentionally enables firmware write access and can corrupt BIOS. Probing avoids the lowest lock-register area but still touches sensitive firmware hub ranges. The PCI driver registration block is disabled; module init performs a manual first-match scan.

## Test/Build Signals
Build is controlled by `CONFIG_MTD_AMD76XROM`. Runtime signals include inability to reserve the ROM window, `ioremap()` failures, no maps found, and warnings when ROM size exceeds the visible window.
