# Research: sources/linux/drivers/mfd/lpc_sch.c

## Purpose
`lpc_sch.c` is a smaller PCI MFD driver for Intel Poulsbo SCH, Tunnel Creek, Centerton, and Quark X1000 LPC/ILB devices. It exposes SMBus, GPIO, and watchdog I/O windows as child platform devices when their decode registers are enabled.

## Important APIs/Data Structures
`enum sch_chipsets` indexes `sch_chipset_info`, which stores per-chipset I/O sizes for SMBus, GPIO, and watchdog blocks. `lpc_sch_populate_cell()` creates a single-resource `struct mfd_cell` for a decoded I/O range.

## Control Flow
Probe attempts to populate cells from `SMBASE`, `GPIO_BASE`, and `WDTBASE`. Disabled or uninitialized windows are skipped, hard errors abort probe, and at least one populated cell is required. Remove calls `mfd_remove_devices()`.

## Dependencies
The file depends on PCI config-space access, ACPI-aware resource conflict behavior through child drivers, and the MFD core. PCI IDs select the chipset info entry.

## Integration Points
It creates `isch_smbus`, `sch_gpio`, and `ie6xx_wdt` platform devices with I/O resources and device IDs based on the PCI device ID. Resource conflicts are ignored at the MFD cell level to preserve legacy access patterns.

## Risks
If firmware leaves all decode registers disabled, probe fails with `-ENODEV`. The driver trusts chipset table sizes and config offsets; wrong IDs would expose incorrect I/O ranges.

## Test/Build Signals
Build with PCI and MFD support. Runtime checks should confirm decoded base addresses, child device creation for supported blocks, and clean removal of platform devices.
