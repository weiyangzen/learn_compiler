# Research: sources/linux/drivers/net/wireless/ti/wl1251/Makefile

## Purpose
This Makefile defines the object composition for the WL1251 core module and its SPI/SDIO bus modules.

## Important APIs/Data Structures
- `wl1251-objs` links `main.o event.o tx.o rx.o ps.o cmd.o acx.o boot.o init.o debugfs.o io.o`.
- `wl1251_spi-objs += spi.o`.
- `wl1251_sdio-objs += sdio.o`.
- `obj-$(CONFIG_WL1251)`, `obj-$(CONFIG_WL1251_SPI)`, and `obj-$(CONFIG_WL1251_SDIO)` add the modules to Kbuild.

## Control Flow
When `CONFIG_WL1251` is built, Kbuild links the shared core from all listed core objects. SPI and SDIO wrappers are built only when their symbols are enabled.

## Dependencies
This file depends on source files in the WL1251 directory and on Kconfig selecting compatible core/bus symbols. It does not directly encode mac80211 or bus dependencies.

## Integration Points
- Connects `acx.c`, `boot.c`, `cmd.c`, `debugfs.c`, and `event.c` in this work item into the WL1251 module.
- Pairs with `wl1251/Kconfig` for module selection.

## Risks
- Adding a new core subsystem requires updating `wl1251-objs`; missing objects surface as unresolved symbols.
- Bus wrapper object names must match the module symbols expected by Kconfig help text.

## Test/Build Signals
- A WL1251 modular build should produce `wl1251.ko` and optional bus modules.
- Link-time errors are the main signal for missing object membership or stale prototypes.
