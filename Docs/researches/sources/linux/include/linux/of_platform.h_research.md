# Research: sources/linux/include/linux/of_platform.h

## Purpose
Declares helpers for populating Linux platform, AMBA, and bus devices from Device Tree nodes.

## Important APIs/data structures
Important APIs include `of_platform_device_create`, `of_platform_device_create_pdata`, `of_platform_bus_probe`, `of_platform_populate`, `of_platform_default_populate`, `of_platform_default_populate_init`, `of_find_device_by_node`, `of_device_alloc`, and AMBA population helpers.

## Control flow
Platform setup code scans a root node, skips or matches bus nodes via match tables, allocates devices, assigns resources and platform data, recurses into child buses, and later uses node lookups to find created platform devices.

## Dependencies
Depends on `of_device.h`, platform device core, AMBA bus support where enabled, resource translation, and OF node matching.

## Integration points
Integrates DT hardware description with the Linux platform bus and early/default device population paths.

## Risks
Overbroad population can create duplicate devices, while missing match tables can skip child buses. Node reference ownership and device cleanup are important on partial failures.

## Test/build signals
Build signals include platform code compiling with `CONFIG_OF_ADDRESS`/AMBA combinations. Runtime signals include expected platform devices under `/sys/bus/platform`, resources populated from DT, and no duplicate probes.
