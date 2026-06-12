# Research: sources/linux/drivers/net/wireless/realtek/rtl818x/Kconfig

## Purpose
This Kconfig file defines the Realtek RTL818x PCI and USB wireless driver options and an automatic LED support helper for RTL8187 USB devices.

## Important APIs/Data Structures
- `config RTL8180`: tristate support for RTL8180/RTL8185/RTL8187SE PCI devices; depends on `MAC80211 && PCI` and selects `EEPROM_93CX6`.
- `config RTL8187`: tristate support for RTL8187/RTL8187B USB devices; depends on `MAC80211 && USB` and selects `EEPROM_93CX6`.
- `config RTL8187_LEDS`: bool helper depending on `RTL8187`, `MAC80211_LEDS`, and compatible `LEDS_CLASS`, defaulting to `y`.

## Control Flow
Kconfig presents separate PCI and USB driver choices under the Realtek vendor menu. Selecting either driver enables EEPROM helper support. The LED helper is automatically enabled only when the USB driver and LED infrastructure are available.

## Dependencies
This file depends on mac80211, PCI or USB bus support, EEPROM 93cx6 support, mac80211 LED support, and LED class support.

## Integration Points
- `realtek/Makefile` uses `CONFIG_RTL8180` and `CONFIG_RTL8187` to descend into `rtl818x/`.
- `rtl818x/Makefile` maps those symbols to `rtl8180/` and `rtl8187/`.
- The PCI driver in this work item is built from `rtl8180/`.

## Risks
- Incorrect dependency expressions can expose drivers that cannot link because bus or mac80211 symbols are absent.
- The LED helper’s dependency on tristate equality must preserve built-in/module combinations.
- Help text includes device examples and support guidance; stale text can mislead config users.

## Test/Build Signals
- `make menuconfig` should show both PCI and USB RTL818x options under Realtek devices.
- `CONFIG_RTL8180=m` should select `EEPROM_93CX6` and build the PCI module.
- `CONFIG_RTL8187_LEDS=y` should appear only for valid RTL8187/mac80211 LED configurations.
