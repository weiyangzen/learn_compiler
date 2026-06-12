# Research: sources/linux/drivers/net/wireless/ath/ar5523/Kconfig

## Purpose
This Kconfig file defines the AR5523 USB wireless driver option.

## Important APIs/Data Structures
- `config AR5523` is a tristate option named "Atheros AR5523 wireless driver support".
- It depends on `MAC80211` and `USB`.
- It selects `ATH_COMMON` and `FW_LOADER`.

## Control Flow
There is no runtime flow. Enabling this option allows Kbuild to compile the AR5523 driver and ensures required common ath and firmware-loading support are selected.

## Dependencies
- `MAC80211` supplies the wireless stack interface used by `ar5523.c`.
- `USB` supplies the bus and URB APIs.
- `FW_LOADER` is required for loading `ar5523.bin` into pre-firmware devices.
- `ATH_COMMON` provides shared ath infrastructure selected through the parent ath build.

## Integration Points
- `drivers/net/wireless/ath/Makefile` descends into `ar5523/` when `CONFIG_AR5523` is enabled.
- `ar5523/Makefile` maps this symbol to `ar5523.o`.
- The driver registers as a USB driver and a mac80211 hardware device at runtime.

## Risks
- Missing firmware support prevents pre-firmware USB IDs from transitioning to operational device IDs.
- The dependency set is narrow; platform builds without USB or mac80211 cannot include this driver.

## Test/Build Signals
- Build with `CONFIG_AR5523=m` or `y` and verify `ar5523.o` links.
- Runtime signal is successful firmware request for `ar5523.bin` on pre-firmware devices and successful mac80211 registration after re-enumeration.
