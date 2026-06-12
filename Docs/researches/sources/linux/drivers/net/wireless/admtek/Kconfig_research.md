# Research: sources/linux/drivers/net/wireless/admtek/Kconfig

## Purpose
This Kconfig file defines ADMtek wireless vendor menu visibility and the ADM8211 driver option.

## Important APIs/Data Structures
- `config WLAN_VENDOR_ADMTEK` gates ADMtek device options.
- `config ADM8211` is a tristate for ADMtek ADM8211 PCI/Cardbus 802.11b devices.
- `ADM8211` depends on `MAC80211 && PCI` and selects `CRC32` and `EEPROM_93CX6`.

## Control Flow
If top-level `WLAN` includes this file and `WLAN_VENDOR_ADMTEK` is enabled, users can select `ADM8211` as built-in or module when mac80211 and PCI are available.

## Dependencies
It depends on top-level wireless Kconfig inclusion, mac80211, PCI, CRC32, and EEPROM 93cx6 support.

## Integration Points
- `drivers/net/wireless/admtek/Makefile` builds `adm8211.o` from `CONFIG_ADM8211`.
- `adm8211.c` uses mac80211, PCI, CRC32, and EEPROM helper APIs selected/required here.

## Risks
- Dependency mistakes can expose the driver without required APIs or hide it unnecessarily.
- Help text lists devices that may have been sold with different chipsets, which can confuse hardware matching.

## Test/Build Signals
- Kconfig should allow `m/y` for `ADM8211` only when `MAC80211` and `PCI` are enabled.
- Enabling the symbol should build or link `adm8211.o`.
