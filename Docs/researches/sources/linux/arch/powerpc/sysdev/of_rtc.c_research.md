# Research: sources/linux/arch/powerpc/sysdev/of_rtc.c

## Purpose
Instantiates RTC platform devices from Open Firmware descriptions for MMIO-mapped RTC/NVRAM chips that do not self-enumerate through a more modern bus stack.

## Important APIs/Data Structures
The main entry point is `of_instantiate_rtc()`. The file-local lookup table `of_rtc_table[]` maps DT `compatible` strings such as `ds1743-nvram` to platform device names like `rtc-ds1742`.

## Control Flow
`of_instantiate_rtc()` iterates the compatibility translation table, then walks all matching DT nodes. For each node it allocates a single `struct resource`, translates the first address resource, logs the discovered mapping, and registers a simple platform device with the translated resource.

## Dependencies
Depends on OF node iteration, resource translation, memory allocation, and generic platform-device registration.

## Integration Points
This file is a bootstrap bridge between OF-described RTC hardware and RTC platform drivers that expect a named platform device rather than direct OF probing.

## Risks
If resource translation fails after the resource object has been allocated, the code continues without freeing it. The compatibility table is tiny and manual, so unsupported RTC variants require explicit table extension.

## Test/Build Signals
There are no tests. Runtime signals are the boot log messages identifying RTC mappings and the presence of the corresponding platform devices.
