# Research: sources/linux/include/linux/sys_soc.h

## Purpose
This header defines the SoC bus registration interface, allowing platform code to expose SoC identity attributes as a device.

## Important APIs/Data Structures
The core structure is `struct soc_device_attribute`, with machine, family, revision, serial number, SoC ID, custom data, and custom attribute group fields. APIs include `soc_device_register()`, `soc_device_unregister()`, `soc_device_to_device()`, `soc_attr_read_machine()`, and conditionally `soc_device_match()`.

## Control Flow
Platform code fills a `soc_device_attribute`, registers it to create a SoC device, and can later unregister it. Consumers can match the registered SoC attributes against a table when `CONFIG_SOC_BUS` is enabled; otherwise matching returns `NULL`.

## Dependencies
The header depends on `linux/device.h` for device and attribute group types.

## Integration Points
It integrates platform identification, sysfs exposure of SoC attributes, and driver or subsystem quirks that select behavior based on SoC matches.

## Risks
Attribute strings and custom data are referenced by the registered device, so their lifetime must cover registration. Disabled `CONFIG_SOC_BUS` makes match attempts always fail, so feature code must tolerate no match.

## Test/Build Signals
Build signals include platform code compiling with both `CONFIG_SOC_BUS` states. Runtime signals include SoC device sysfs attributes, successful match-table lookups, and clean unregister without dangling attribute data.
