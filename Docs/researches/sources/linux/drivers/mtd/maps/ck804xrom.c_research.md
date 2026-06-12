# Research: sources/linux/drivers/mtd/maps/ck804xrom.c

## Purpose
`ck804xrom.c` exposes BIOS flash on NVIDIA CK804 and MCP55 southbridges as MTD devices.

## Important APIs/Data Structures
`struct ck804xrom_window` stores one ROM aperture and the list of discovered maps. `struct ck804xrom_map_info` stores each probed flash map. The `win_size_bits` module parameter overrides firmware window enables; device IDs distinguish CK804 and MCP55 sizing logic.

## Control Flow
Module init manually scans supported PCI IDs, then `ck804xrom_init_one()` programs window-size registers, computes the top-of-memory physical aperture, optionally reserves it, enables ROM writes, ioremaps the aperture, and probes every 64 KiB with supported bank widths and CFI/JEDEC probes. Found MTDs are registered and linked for cleanup. Remove disables write access, unregisters devices, releases resources, unmaps, and drops the PCI device.

## Dependencies
The driver depends on PCI config-space semantics for NVIDIA southbridges, MTD CFI/Jedec probing, `simple_map_init()`, resource management, and high-address firmware memory windows.

## Integration Points
It integrates with the MTD core via `mtd_device_register()` and supplies `map_info` windows to chip probes. It does not use normal live PCI driver binding because the `pci_driver` block is disabled.

## Risks
Firmware write enable can brick systems. The file contains an apparent stray `#endif` in the probing area, so buildability should be verified in this tree. MCP55 size handling is hardcoded to a 16 MiB aperture.

## Test/Build Signals
Build is controlled by `CONFIG_MTD_CK804XROM`. Runtime indicators include resource reservation errors, `ioremap()` failure, no discovered map structures, and ROM-size trimming warnings.
