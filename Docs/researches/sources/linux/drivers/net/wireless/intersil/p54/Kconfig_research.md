# Research: sources/linux/drivers/net/wireless/intersil/p54/Kconfig

## Purpose
This Kconfig file defines the Prism54 softmac driver family configuration: common support plus USB, PCI, SPI, optional SPI fallback EEPROM, and LED support.

## Important APIs/data structures
Primary symbols are `P54_COMMON`, `P54_USB`, `P54_PCI`, `P54_SPI`, `P54_SPI_DEFAULT_EEPROM`, and `P54_LEDS`. `P54_COMMON` depends on `MAC80211` and selects `FW_LOADER` and `CRC_CCITT`. Bus symbols depend on common support plus their bus subsystem. `P54_USB` also selects `CRC32`. `P54_LEDS` depends on mac80211 LED support and compatible LED class configuration.

## Control flow
Users select common support first, then choose bus front ends. SPI users may include a built-in fallback EEPROM blob if external firmware loading of `3826.eeprom` fails. LED support is a hidden boolean enabled by default when dependencies allow it.

## Dependencies
The file depends on mac80211, firmware loading, CRC helpers, USB, PCI, SPI master, and LED class/mac80211 LED Kconfig symbols.

## Integration points
The selected symbols drive `p54/Makefile`, which builds `p54common.o` plus optional bus modules and LED object inclusion. The help text documents firmware requirements consumed by the bus drivers.

## Risks
Incorrect dependencies can produce drivers without required framework support. Enabling `P54_SPI_DEFAULT_EEPROM` embeds a generic calibration blob, which is useful for fallback but less device-specific than a board-provided EEPROM image. LED dependency logic must remain compatible with module/built-in combinations.

## Test/build signals
Configuration signals include module names `p54common`, `p54usb`, `p54pci`, and `p54spi`. Build signals include selected CRC/FW_LOADER dependencies and conditional inclusion of `led.o` and the SPI EEPROM fallback.
