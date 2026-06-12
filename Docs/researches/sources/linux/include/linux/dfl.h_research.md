# Research: sources/linux/include/linux/dfl.h

## Purpose
This header defines the public bus-facing interface for Intel FPGA Device Feature List devices. It gives feature drivers a device/driver model around DFL feature IDs and revision metadata.

## Important APIs/Data Structures
`enum dfl_id_type` classifies feature IDs. `struct dfl_device` embeds `struct device` and stores ID type, feature ID, revision, parameter table, MMIO resource count, interrupt count, and feature-private data. `struct dfl_driver` embeds `struct device_driver` and provides `probe`, `remove`, and an ID table.

## Control Flow
Feature drivers register with `dfl_driver_register()` or `module_dfl_driver()`. The DFL bus matches devices to `id_table`, calls `probe`, and later calls `remove` during detach. `dfh_find_param()` lets a driver query parameters parsed from a feature header.

## Dependencies
The header depends on the Linux driver model, module ownership, resources, and DFL-specific device enumeration performed elsewhere.

## Integration Points
It integrates feature-specific FPGA drivers with common DFL enumeration, sysfs/device lifetime, MMIO resources, and interrupt provisioning.

## Risks
Drivers must interpret IDs and revision fields correctly because feature layout can differ across FPGA revisions. Parameter counts and MMIO/IRQ resources must be validated before use.

## Test/Build Signals
Build signals include DFL feature drivers compiling with the registration macros. Runtime signals include successful bind/unbind, correct parameter discovery through `dfh_find_param()`, and resource mapping errors being surfaced during probe.
