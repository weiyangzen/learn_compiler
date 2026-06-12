# Research: sources/linux/drivers/net/wireless/ti/wl12xx/Kconfig

## Purpose
`Kconfig` declares the build option for the wl12xx chip-specific module that plugs into the shared TI `wlcore` driver.

## Important APIs/Data Structures
The main symbol is `WL12XX`, configured as a tristate "TI wl12xx support". It depends on `WLCORE`, selects `WLCORE_SDIO`, and defaults to module when `WLCORE` is enabled.

## Control Flow
There is no runtime flow. Kconfig resolution controls whether wl12xx objects are compiled and whether the SDIO support dependency is selected.

## Dependencies
The symbol depends on the `WLCORE` subsystem. `select WLCORE_SDIO` means enabling wl12xx pulls in SDIO transport support even though `main.c` itself is a platform driver using wlcore bus data.

## Integration Points
The build system uses this symbol in the wl12xx Makefile to include `wl12xx.o`. Kernel configuration menus present this option under the TI wireless driver area.

## Risks
Improper dependency changes can produce link failures against wlcore symbols or omit required transport code. Defaulting to module affects distribution build outputs.

## Test/Build Signals
Kconfig tests are `make oldconfig/menuconfig` visibility and kernel/module builds with `CONFIG_WLCORE=m` and `CONFIG_WL12XX=m/y`. A successful build produces the wl12xx module with wlcore dependencies satisfied.
