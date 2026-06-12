# Research: sources/linux/drivers/net/wireless/rsi/Kconfig

## Purpose
This Kconfig file defines configuration options for Redpine Signals RSI wireless support. It gates the vendor menu, core 91x driver, debugfs support, SDIO bus support, USB bus support, and WLAN/BT coexistence.

## Important APIs/Data Structures
The configuration symbols are `WLAN_VENDOR_RSI`, `RSI_91X`, `RSI_DEBUGFS`, `RSI_SDIO`, `RSI_USB`, and `RSI_COEX`. `RSI_91X` is the main tristate core driver and depends on `MAC80211`. `RSI_SDIO` depends on `MMC && RSI_91X`, `RSI_USB` depends on `USB && RSI_91X`, and `RSI_COEX` depends on Bluetooth plus `RSI_91X`, with an additional module/built-in compatibility restriction.

## Control Flow
Kconfig evaluation first checks `WLAN_VENDOR_RSI`; if disabled, the RSI submenu is skipped. Enabling `RSI_91X` unlocks optional debugfs, SDIO, USB, and coexistence choices. `RSI_91X` selects `BT_HCIRSI` when coexistence is enabled.

## Dependencies
This file depends on broader kernel networking configuration symbols: mac80211 for core WLAN operation, MMC for SDIO, USB for USB transport, and BT for coexistence. Defaults set the vendor and debug/coex choices to enabled and the bus transports to modules where possible.

## Integration Points
The selected symbols drive `rsi/Makefile` object inclusion. `CONFIG_RSI_COEX` controls compilation of `rsi_91x_coex.o` and conditional paths in core/HAL code. `CONFIG_RSI_DEBUGFS` controls debugfs object inclusion.

## Risks
The coexistence symbol has a built-in/module dependency constraint to avoid selecting a Bluetooth HCI component in an impossible linkage combination. Defaults of `m` for bus support mean distro builds may produce transport modules even when the core is modular.

## Test/Build Signals
Build signals include menuconfig visibility, generated `CONFIG_RSI_*` values, and the expected modules: core `rsi_91x`, optional `rsi_usb`, optional `rsi_sdio`, plus coex/debugfs objects when enabled.
