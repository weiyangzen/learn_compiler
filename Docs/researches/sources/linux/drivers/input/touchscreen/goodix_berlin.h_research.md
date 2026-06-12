# Research: sources/linux/drivers/input/touchscreen/goodix_berlin.h

## Purpose
`goodix_berlin.h` is the shared interface between the Goodix Berlin common core and its I2C/SPI transport drivers. It abstracts per-IC address differences and exposes the common probe, PM operations, and sysfs attribute groups.

## Important APIs/Data Structures
`struct goodix_berlin_ic_data` carries firmware-version address, IC-info address, and SPI-only read prefix/dummy lengths. `goodix_berlin_probe()` is the core initialization API called by bus drivers after they create a regmap. The file also exports `goodix_berlin_pm_ops` and `goodix_berlin_groups` for bus driver registration.

## Control Flow
The header itself has no executable flow. Bus-specific probe code selects an IC descriptor from its match table, initializes a regmap over I2C or SPI, then calls `goodix_berlin_probe()` with the device, IRQ, input bus ID, regmap, and descriptor.

## Dependencies
It includes only `linux/pm.h` and forward-declares `struct device`, `struct input_id`, and `struct regmap`, keeping the transport/core boundary small.

## Integration Points
The constants `GOODIX_BERLIN_FW_VERSION_INFO_ADDR_A/D` and `GOODIX_BERLIN_IC_INFO_ADDR_A/D` are used by I2C/SPI drivers to build `goodix_berlin_ic_data`. Core code consumes those descriptors to read firmware and IC metadata. Transport drivers attach `goodix_berlin_groups` as `dev_groups` and use `goodix_berlin_pm_ops` for suspend/resume.

## Risks
Incorrect descriptor addresses or read-prefix lengths will make the common core validate the wrong buffers or parse invalid IC info. Because the common probe assumes a working regmap and IRQ, transport drivers must pass coherent bus-specific setup.

## Test/Build Signals
Build signals are external references resolved by `goodix_berlin_core.c` and consumed by the I2C/SPI files. There are no module macros in the header; correctness is visible through successful linkage of the Berlin core and transports.
