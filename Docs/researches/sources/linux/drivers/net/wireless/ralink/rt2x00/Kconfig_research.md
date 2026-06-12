# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/Kconfig

## Purpose
This Kconfig file defines the rt2x00 Ralink driver family, individual PCI/USB/SoC drivers, shared library symbols, feature selectors, and debug options.

## Important APIs/data structures
- `menuconfig RT2X00` gates the driver family and depends on `MAC80211 && HAS_DMA`.
- Device drivers: `RT2400PCI`, `RT2500PCI`, `RT61PCI`, `RT2800PCI`, `RT2500USB`, `RT73USB`, `RT2800USB`, and `RT2800SOC`.
- Variant toggles: `RT2800PCI_RT33XX`, `RT2800PCI_RT35XX`, `RT2800PCI_RT53XX`, `RT2800PCI_RT3290`, and USB equivalents including unknown-device support.
- Shared libraries: `RT2800_LIB`, `RT2800_LIB_MMIO`, `RT2X00_LIB_MMIO`, `RT2X00_LIB_PCI`, `RT2X00_LIB_USB`, and `RT2X00_LIB`.
- Feature symbols: `RT2X00_LIB_FIRMWARE`, `RT2X00_LIB_CRYPTO`, `RT2X00_LIB_LEDS`, `RT2X00_LIB_DEBUGFS`, and `RT2X00_DEBUG`.

## Control flow
Enabling an individual driver selects the required shared libraries and helper features. PCI drivers select PCI/MMIO support and, where needed, EEPROM and firmware/crypto helpers. USB drivers select USB support and optional firmware/crypto helpers. RT2800 variants appear only under their parent driver. Library symbols are mostly hidden and selected by concrete drivers.

## Dependencies
The family depends on mac80211 and DMA support. Individual drivers depend on bus support (`PCI`, `USB`, or OF/SoC conditions), and feature symbols depend on firmware loader, CRC libraries, LED class, or mac80211 debugfs depending on option.

## Integration points
- `ralink/Makefile` enters the rt2x00 directory when `CONFIG_RT2X00` is enabled.
- `rt2x00/Makefile` maps these config symbols to library and driver object files.
- The driver C files register mac80211/PCI/USB/SoC modules selected here.

## Risks
- Incorrect `select` chains can produce missing helper objects or unusable drivers.
- `RT2X00_LIB_LEDS` has conditional defaults tied to built-in/module combinations with `LEDS_CLASS`; mixed module configurations need coverage.
- Experimental/unknown RT2800 variant options can expose hardware paths with less confidence.
- Hidden library symbols should remain implementation details; direct user selection would make invalid combinations easier.

## Test/build signals
- Kconfig parsing should succeed under common allmodconfig/allyesconfig and minimal configs.
- Selecting `RT2400PCI` or `RT2500PCI` should select `RT2X00_LIB_MMIO`, `RT2X00_LIB_PCI`, and `EEPROM_93CX6`.
- Building selected drivers should produce matching modules named in help text, such as `rt2400pci` and `rt2500pci`.
