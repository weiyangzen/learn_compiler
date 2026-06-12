# Research: sources/linux/drivers/net/wireless/realtek/Kconfig

## Purpose
This Kconfig file declares the top-level Realtek wireless vendor menu and includes the specific Realtek wireless driver family Kconfig files.

## Important APIs/Data Structures
- `config WLAN_VENDOR_REALTEK` is a boolean vendor gate with default `y`.
- The `if WLAN_VENDOR_REALTEK` block sources child Kconfig files for `rtl818x`, `rtlwifi`, `rtl8xxxu`, `rtw88`, and `rtw89`.

## Control Flow
Kconfig evaluation first presents the vendor toggle. When enabled, it loads the child driver menus; when disabled, it hides those Realtek-specific driver choices without directly changing compiled objects itself.

## Dependencies
This file depends on the wider wireless Kconfig hierarchy to source it under the WLAN vendor section. It also depends on the child Kconfig files existing at the listed paths.

## Integration Points
- The top-level wireless Kconfig includes this file to expose Realtek devices.
- `sources/linux/drivers/net/wireless/realtek/Makefile` consumes the config symbols selected by the child files.

## Risks
- Removing or renaming a `source` line hides an entire driver family.
- The help text explicitly says the vendor bool does not directly affect the kernel build; changing this semantics could surprise existing configs.
- Default `y` keeps submenus visible by default and affects configurator UX.

## Test/Build Signals
- `make menuconfig`, `oldconfig`, or `allmodconfig` should show Realtek wireless menus when `WLAN_VENDOR_REALTEK=y`.
- Build signals come indirectly from child driver symbols such as `CONFIG_RTL8180`, `CONFIG_RTL8187`, `CONFIG_RTLWIFI`, `CONFIG_RTL8XXXU`, `CONFIG_RTW88`, and `CONFIG_RTW89`.
