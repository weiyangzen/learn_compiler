# Research: sources/linux/drivers/net/wireless/ti/wl12xx/Makefile

## Purpose
The wl12xx Makefile defines the object list for the wl12xx chip-specific module.

## Important APIs/Data Structures
It builds `wl12xx.o` from `main.o`, `cmd.o`, `acx.o`, `debugfs.o`, `scan.o`, and `event.o`, and gates the module on `CONFIG_WL12XX`.

## Control Flow
There is no runtime control flow. Build control flow is simple: when `CONFIG_WL12XX` is enabled, Kbuild links the listed objects into `wl12xx.o`.

## Dependencies
The list references `scan.o`, which is outside this work item but is part of the module. The source files rely on wlcore symbols and headers from `../wlcore`.

## Integration Points
Kconfig enables this Makefile entry. Module metadata in `main.c` describes firmware dependencies for the resulting object.

## Risks
Omitting a required object causes unresolved symbols for `wl12xx_scan_*` or chip callbacks. Adding objects without Kconfig dependencies could break partial builds.

## Test/Build Signals
The primary signal is successful Kbuild of `drivers/net/wireless/ti/wl12xx/wl12xx.o` under `CONFIG_WL12XX`. Link output should include command, ACX, debugfs, scan, event, and main symbols.
