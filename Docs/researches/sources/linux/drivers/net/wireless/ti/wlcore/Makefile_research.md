# Research: sources/linux/drivers/net/wireless/ti/wlcore/Makefile

## Purpose
Defines Kbuild object lists for the common wlcore module and its SPI/SDIO transport modules.

## Important APIs and Data Structures
- `wlcore-objs` links common files: main, cmd, io, event, tx, rx, ps, acx, boot, init, debugfs, scan, sysfs, and vendor_cmd.
- `wlcore_spi-objs` and `wlcore_sdio-objs` build transport-specific modules.
- `wlcore-$(CONFIG_NL80211_TESTMODE) += testmode.o` conditionally includes testmode support.
- `obj-$(CONFIG_WLCORE)`, `obj-$(CONFIG_WLCORE_SPI)`, and `obj-$(CONFIG_WLCORE_SDIO)` connect config symbols to modules.

## Control Flow
Kbuild links the listed object files according to enabled configuration symbols. There is no runtime flow in this file.

## Dependencies
- Consumes configuration symbols from `wlcore/Kconfig`.
- Common objects provide exported symbols consumed by lower drivers such as wl18xx and wl12xx.

## Integration Points
This file determines which wlcore implementation files are present for lower-driver linking. It also keeps bus transports separate from the common driver.

## Risks
- Missing common objects cause unresolved symbols in wlcore or lower drivers.
- Adding optional objects without matching Kconfig guards can break minimal builds.
- Testmode object inclusion depends on the nl80211 testmode symbol and should not be unconditional.

## Test/Build Signals
- Kernel builds should produce `wlcore.o`/`wlcore.ko` and optional `wlcore_spi`/`wlcore_sdio` modules.
- Linker failures identify stale object lists or missing conditional dependencies.
