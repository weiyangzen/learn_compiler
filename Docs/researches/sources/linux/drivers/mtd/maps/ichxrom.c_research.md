# Research: sources/linux/drivers/mtd/maps/ichxrom.c

## Purpose
`ichxrom.c` maps BIOS flash on Intel ICH2/3/4/5-style controller hubs as MTD devices.

## Important APIs/Data Structures
`struct ichxrom_window` stores one firmware-hub aperture and its maps. `struct ichxrom_map_info` stores per-chip map state. Constants describe BIOS control and firmware decode registers.

## Control Flow
Module init manually scans supported Intel PCI devices. `ichxrom_init_one()` reads decode registers to find the continuous ROM window, extends it downward for firmware-hub lock registers, refuses locked firmware write control, enables writes, reserves and ioremaps the aperture, then probes every 64 KiB with supported bank widths and `cfi_probe`/`jedec_probe`. Found MTD devices are registered and added to the cleanup list. Cleanup disables writes, unregisters MTDs, destroys maps, releases resources, and unmaps.

## Dependencies
The driver depends on PCI config-space access, MTD map/chip probing, CFI flash internals for chip start offset adjustment, and high physical firmware windows.

## Integration Points
It bypasses normal PCI driver registration and instead performs manual device discovery at module init. MTD integration is through raw `mtd_device_register()` with no partition parser.

## Risks
Enabling BIOS writes is inherently dangerous. Resource reservation failure is tolerated, so the driver may operate on memory ranges also claimed by firmware. Probing firmware hub lock regions is guarded by limiting to the last 4 MiB.

## Test/Build Signals
Build is gated by `CONFIG_MTD_ICHXROM`. Runtime logs indicate closed ROM windows, firmware write-control refusal, ioremap failures, no maps found, and ROM-size trimming.
