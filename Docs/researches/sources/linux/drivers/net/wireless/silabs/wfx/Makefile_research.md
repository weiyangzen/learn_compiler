# Research: sources/linux/drivers/net/wireless/silabs/wfx/Makefile

## Purpose
This Makefile defines the composite WFX driver object and selects transport object files based on SPI and MMC configuration.

## Important APIs/Data Structures
`wfx-y` lists core objects: BH, low-level I/O, firmware I/O, HIF TX/RX/MIB, queues, data paths, scan, station, key, main, and debug. `wfx-$(CONFIG_SPI)` adds `bus_spi.o`. `wfx-$(subst m,y,$(CONFIG_MMC))` adds `bus_sdio.o` even when MMC is modular. `obj-$(CONFIG_WFX) += wfx.o` emits the final composite.

## Control Flow
kbuild composes `wfx.o` from the listed objects, with `CFLAGS_debug.o = -I$(src)` to support tracepoint include generation in `debug.c`.

## Dependencies
It depends on kbuild composite object semantics and the `CONFIG_SPI`, `CONFIG_MMC`, and `CONFIG_WFX` symbols.

## Integration Points
This file is the build integration point for all WFX source files in the requested set.

## Risks
Missing a core object produces unresolved symbols in the mac80211 ops, HIF helpers, or bus registration. The MMC substitution is intentional; changing it can break `CONFIG_MMC=m` builds.

## Test/Build Signals
Signals include compiling with SPI only, MMC only, both transports, and WFX disabled; checking `debug.o` tracepoint compilation; and confirming `wfx.ko` contains the expected transport registration paths.
