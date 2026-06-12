# Research: sources/linux/drivers/net/wireless/ath/ath9k/Kconfig

## Purpose

This Kconfig file declares the build-time configuration surface for the ath9k family. It defines hidden library symbols for shared ath9k hardware/common code, user-visible options for PCI, AHB, USB HTC, debugging, regulatory certification features, dynamic ACK, Wake-on-Wireless, rfkill, channel context, random number generation, spectral scan, and EEPROM-less PCI loader support.

## Important APIs/Data Structures

- `config ATH9K` is the main mac80211-based Atheros 802.11n PCI/AHB driver option. It depends on `MAC80211` and `HAS_DMA`, selects `ATH9K_HW`, `ATH9K_COMMON`, and optionally `MAC80211_LEDS`.
- `config ATH9K_HW` and `config ATH9K_COMMON` are hidden tristate symbols used by the Makefile to build reusable hardware and common modules.
- `config ATH9K_PCI`, `config ATH9K_AHB`, and `config ATH9K_HTC` select bus-specific support for PCI/PCIe, platform/AHB device-tree SoCs, and USB HTC devices.
- Feature symbols include `ATH9K_BTCOEX_SUPPORT`, `ATH9K_DEBUGFS`, `ATH9K_STATION_STATISTICS`, `ATH9K_TX99`, `ATH9K_DFS_CERTIFIED`, `ATH9K_DYNACK`, `ATH9K_WOW`, `ATH9K_RFKILL`, `ATH9K_CHANNEL_CONTEXT`, `ATH9K_PCOEM`, `ATH9K_HWRNG`, and `ATH9K_COMMON_SPECTRAL`.
- `ATH9K_DFS_DEBUGFS` is a default-y helper gated by debugfs and DFS certification.

## Control Flow

Kconfig symbols drive compilation rather than runtime control flow. Selecting `ATH9K` causes `ATH9K_HW` and `ATH9K_COMMON` to be built and enables optional bus and feature objects based on dependent symbols. Enabling `ATH9K_HTC` similarly selects shared hardware/common code while building the USB HTC driver. Several options are deliberately off by default because they are certification, experimental, platform-specific, or expert-only features.

## Dependencies

This file depends on global kernel configuration symbols such as `MAC80211`, `HAS_DMA`, `PCI`, `OF`, `USB`, `DEBUG_FS`, `MAC80211_DEBUGFS`, `CFG80211_CERTIFICATION_ONUS`, `PM`, `RFKILL`, `HW_RANDOM`, `LEDS_CLASS`, `MAC80211_LEDS`, and `RELAY`. It is consumed by the kernel Kconfig system and by the ath9k Makefile through `CONFIG_ATH9K*` variables.

## Integration Points

The declared symbols map directly to object selection in `sources/linux/drivers/net/wireless/ath/ath9k/Makefile`. `ATH9K_AHB` enables `ahb.o`; `ATH9K_PCI` enables `pci.o`; debug, DFS, WoW, RNG, station statistics, common debug, spectral, dynamic ACK, PC OEM, and Bluetooth coexistence options all add or remove specific compilation units. The dependency expressions also gate which platforms can expose each option.

## Risks

- Incorrect dependencies can expose a build option without required kernel subsystems, causing compile or link failures.
- Default-y options such as Bluetooth coexistence and PCI support affect build size and behavior unless constrained by dependencies.
- Certification options such as `ATH9K_TX99` and `ATH9K_DFS_CERTIFIED` intentionally change driver capabilities and must not be enabled casually.
- Hidden shared-library symbols must stay selected by all driver variants that need them, especially `ATH9K` and `ATH9K_HTC`.
- `ATH9K_RFKILL` and `ATH9K_HWRNG` use dependency expressions involving tristate equality; mistakes there can create invalid built-in/module combinations.

## Test/Build Signals

Useful signals are `allyesconfig`, `allmodconfig`, and focused builds with `ATH9K`, `ATH9K_HTC`, `ATH9K_AHB`, debugfs, WoW, dynamic ACK, spectral scan, and rfkill toggled. Build output should show matching object inclusion in the ath9k Makefile, no unmet direct dependencies, and no link errors from optional objects referencing disabled subsystems.
