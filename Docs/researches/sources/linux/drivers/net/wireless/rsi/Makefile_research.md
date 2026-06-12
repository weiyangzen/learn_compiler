# Research: sources/linux/drivers/net/wireless/rsi/Makefile

## Purpose
This Makefile defines the object composition for the RSI 91x wireless driver and its USB/SDIO bus modules.

## Important APIs/Data Structures
`rsi_91x-y` aggregates core objects: main, core scheduler/TX path, mac80211 integration, management, HAL/firmware loading, and power save. Conditional additions are `rsi_91x_coex.o` under `CONFIG_RSI_COEX` and `rsi_91x_debugfs.o` under `CONFIG_RSI_DEBUGFS`. `rsi_usb-y` contains USB bus files and `rsi_sdio-y` contains SDIO bus files. `obj-$(CONFIG_RSI_91X)`, `obj-$(CONFIG_RSI_SDIO)`, and `obj-$(CONFIG_RSI_USB)` select final modules.

## Control Flow
Kbuild expands `rsi_91x-y` into the linked core driver when `CONFIG_RSI_91X` is enabled. Transport modules are built independently when their bus symbols are enabled. Conditional object lines add optional feature code without changing source-level includes.

## Dependencies
This file depends on the Kconfig symbols from `rsi/Kconfig` and on the listed C files existing in the same directory. It also depends on Kbuild conventions for composite module variables.

## Integration Points
The Makefile is the build bridge between configuration and source: `rsi_91x_core.c`, `rsi_91x_hal.c`, `rsi_91x_coex.c`, and `rsi_91x_debugfs.c` are included according to these lines. USB and SDIO transport modules bind to the shared core through common structures and host interface operations.

## Risks
Conditional compilation must match source-level `#ifdef CONFIG_RSI_COEX` and debugfs assumptions. If bus modules are enabled without the core symbol, Kconfig should prevent invalid linkage through dependencies.

## Test/Build Signals
Expected build outputs are `rsi_91x.o` for core, `rsi_usb.o` for USB, and `rsi_sdio.o` for SDIO. Enabling coex/debugfs should add exactly their corresponding objects to the core composite module.
