# Research: sources/linux/drivers/soc/microchip/mpfs-control-scb.c

## Purpose
This driver binds the PolarFire SoC control SCB syscon node and registers child devices for functionality implemented elsewhere, currently the `mpfs-tvs` MFD cell.

## Important APIs/Data Structures
The main data structure is the `mpfs_control_scb_devs` `mfd_cell` array containing `MFD_CELL_NAME("mpfs-tvs")`. The driver uses `devm_mfd_add_devices()` and an OF match table for `microchip,mpfs-control-scb`.

## Control Flow
When the platform device probes, `mpfs_control_scb_probe()` calls `devm_mfd_add_devices()` with the static child list. Driver registration is via `module_platform_driver()`, so module init/exit is handled by platform-driver helpers.

## Dependencies
It includes OF, MFD core, syscon, and platform-device infrastructure. The Makefile builds it under `POLARFIRE_SOC_SYSCONS`, whose Kconfig selects `MFD_CORE`.

## Integration Points
The driver is a parent/child bridge between a device-tree syscon node and the `mpfs-tvs` child platform driver. It relies on the syscon binding and parent register block being described correctly, but it does not itself access registers.

## Risks
Probe has only one operation, so failures are limited to child-device registration. A missing or incompatible child driver leaves only the MFD child device present. Any future additional cells will share the same parent lifetime and devm cleanup semantics.

## Test/Build Signals
Build with `CONFIG_POLARFIRE_SOC_SYSCONS=y`. Runtime evidence is a platform device matching `microchip,mpfs-control-scb` and successful creation of the `mpfs-tvs` child without `devm_mfd_add_devices()` errors.
