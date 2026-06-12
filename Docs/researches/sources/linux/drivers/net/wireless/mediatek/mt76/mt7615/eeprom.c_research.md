# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/eeprom.c

## Purpose
This file loads, validates, merges, and interprets EEPROM/OTP calibration data for MT7615, MT7622, MT7611, and MT7663 variants. It derives band support, chain masks, MAC address, target transmit power indexes, power delta indexes, and optional calibration-free OTP overrides.

## Important APIs/Data Structures
Public APIs are `mt7615_eeprom_get_target_power_index()`, `mt7615_eeprom_get_power_delta_index()`, and `mt7615_eeprom_init()`. Internal helpers read efuse blocks (`mt7615_efuse_read()`), initialize OTP storage (`mt7615_efuse_init()`), load EEPROM storage (`mt7615_eeprom_load()`), validate chip IDs (`mt7615_check_eeprom()`), parse hardware band and chain capability, and merge OTP calibration data when device-tree opts in.

The code uses EEPROM field offsets and masks from `eeprom.h`, including chip IDs, MAC address, NIC configuration, Wi-Fi band selection, target-power tables, rate-power tables, and calibration flags.

## Control Flow
`mt7615_eeprom_init()` calls `mt7615_eeprom_load()` to allocate EEPROM storage and read OTP/efuse. It validates the EEPROM chip ID. If validation fails but OTP data exists, it copies OTP data into EEPROM storage; otherwise it marks `flash_eeprom` and optionally merges calibration-free OTP data into flash EEPROM data. It then parses hardware capabilities, copies the MAC address into the primary mt76 PHY, and applies mt76 EEPROM override handling.

Target power lookup branches first by MT7663, then by chain index, band, external PA/TSSI state, and 5 GHz channel group. Calibration merge paths are gated by the OF property `mediatek,eeprom-merge-otp` and chip ID.

## Dependencies
The file depends on Linux OF helpers, `mt7615.h`, and `eeprom.h`. It uses mt76 EEPROM helpers, register reads, efuse control registers, unaligned little-endian helpers, cfg80211 channel/band data, and device-tree properties.

## Integration Points
Initialization code calls `mt7615_eeprom_init()` during probe. `init.c` uses the parsed band/chain capabilities and MAC address for wiphy setup and tx-power initialization. `mcu.c` sends the EEPROM buffer to firmware and applies calibration data for DCOC/DPD. Channel setup relies on the `flash_eeprom` flag and calibration flags.

## Risks
EEPROM offsets are chip-specific and dense; using an MT7615 offset for MT7663 or vice versa can produce invalid power limits or chain masks. Falling back to OTP data after EEPROM validation failure assumes OTP was fully readable. Calibration-free OTP merge is opt-in through device tree, so board files must be correct. Power calculations assume target-power table shape and channel group mapping are aligned with firmware expectations.

## Test/Build Signals
Build signals include no missing EEPROM field definitions and successful export resolution. Runtime signals include valid chip ID detection, nonzero MAC address, correct 2 GHz/5 GHz capability flags, expected chainmask/antenna mask, sane per-channel max power, successful `mt76_eeprom_override()`, and no efuse timeout errors during probe.
