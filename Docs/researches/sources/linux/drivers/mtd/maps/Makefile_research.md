# Research: sources/linux/drivers/mtd/maps/Makefile

## Purpose
This Makefile connects MTD map-driver Kconfig symbols to object files and composes the multi-file `physmap` object.

## Important APIs/Data Structures
The important build units are `map_funcs.o`, many one-file board drivers, `pci.o`, `pcmciamtd.o`, `plat-ram.o`, and `physmap.o`. `physmap-y` always includes `physmap-core.o`, while optional helpers add `physmap-versatile.o`, `physmap-gemini.o`, and `physmap-ixp4xx.o`.

## Control Flow
Kbuild includes `map_funcs.o` when complex mappings are enabled. Each `obj-$(CONFIG_...)` line adds the corresponding map driver for built-in or module compilation. The `physmap-*` assignments are folded into the `physmap` composite object.

## Dependencies
This file relies on Kconfig for architecture and bus dependencies. Functional dependencies include `map_funcs.o` providing out-of-line `simple_map_init()` behavior when complex mappings are enabled, and optional physmap helper headers matching their object inclusion.

## Integration Points
It integrates the map drivers with the broader MTD build. Map drivers expose memory windows to chip probes such as CFI, JEDEC, ROM, RAM, and QINFO.

## Risks
An incorrect composite-object rule can omit platform-specific physmap behavior while headers still compile fallback stubs. A missing `obj-*` line would make a visible Kconfig symbol produce no driver.

## Test/Build Signals
Build tests should toggle `CONFIG_MTD_COMPLEX_MAPPINGS`, `CONFIG_MTD_PHYSMAP`, and individual map-driver symbols, then confirm the expected objects are built.
