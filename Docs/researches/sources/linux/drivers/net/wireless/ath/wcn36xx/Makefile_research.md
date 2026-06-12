# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/Makefile

## Purpose
The `Makefile` defines the object composition for the `wcn36xx` wireless driver.

## Important APIs and Data Structures
It sets `obj-$(CONFIG_WCN36XX) := wcn36xx.o` and lists component objects in `wcn36xx-y`: `main.o`, `dxe.o`, `txrx.o`, `smd.o`, `pmc.o`, `debug.o`, and `firmware.o`. It adds `testmode.o` under `CONFIG_NL80211_TESTMODE`.

## Control Flow
Kbuild expands the object list based on configuration symbols. There is no runtime control flow.

## Dependencies
The Makefile depends on Kbuild conventions and symbols declared elsewhere, especially `CONFIG_WCN36XX` from Kconfig and `CONFIG_NL80211_TESTMODE` from wireless configuration.

## Integration Points
It wires `dxe.c` and `debug.c` from this work item into the complete `wcn36xx.o` module and includes testmode support when configured.

## Risks
Missing an object here can produce unresolved symbols or disabled functionality. Including `debug.o` unconditionally means `debug.c` must compile cleanly both with and without `CONFIG_WCN36XX_DEBUGFS`, relying on preprocessor guards.

## Test and Build Signals
Build `CONFIG_WCN36XX=m/y` with `CONFIG_NL80211_TESTMODE` both enabled and disabled. Confirm `wcn36xx.o` links and contains expected DXE/debug/testmode symbols according to configuration.
