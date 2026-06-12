# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/eeprom.h

## Purpose
This header defines the mt7615-family EEPROM layout used by EEPROM loading, power-limit calculation, calibration loading, and firmware buffer setup. It centralizes base EEPROM size extensions for DCOC and TX DPD calibration blobs, chip-specific maximum valid offsets, field offsets, bit masks, band-selection enums, channel-group enums, and small helper functions.

## Important APIs/Data Structures
The DCOC and TXDPD sections are appended after `MT7615_EEPROM_SIZE`, with `MT7615_EEPROM_FULL_SIZE` covering the base EEPROM plus all calibration blocks. `enum mt7615_eeprom_field` defines offsets for chip ID, version, MAC address, NIC configuration, Wi-Fi configuration, calibration flags, target-power tables, rate-power tables, hardware config, and chip-specific maximum offsets.

Masks include rate-power value/sign/enable bits, calibration flags (`MT_EE_CALDATA_FLASH_TX_DPD`, `MT_EE_CALDATA_FLASH_RX_CAL`), TX/RX chain masks, MT7663 hardware TX mask, TSSI flags, and band-selection bits. `enum mt7615_eeprom_band` and `enum mt7615_channel_group` classify EEPROM band capabilities and 5 GHz regulatory/channel groups.

Inline helpers are `mt7615_get_channel_group()` and `mt7615_ext_pa_enabled()`.

## Control Flow
There is no complex executable flow. `mt7615_get_channel_group()` maps a channel number to one of the 5 GHz EEPROM power groups using ordered threshold checks. `mt7615_ext_pa_enabled()` checks EEPROM TSSI bits for 2 GHz or 5 GHz and reports external PA mode when TSSI is not set.

## Dependencies
The header includes `mt7615.h` and therefore depends on mt76/mac80211 types and chip helpers. It uses Linux bit macros, `NL80211_BAND_2GHZ/5GHZ`, and `struct mt7615_dev` with populated `dev->mt76.eeprom.data`.

## Integration Points
`eeprom.c` uses the layout to load, validate, parse, and merge EEPROM data. `init.c` uses power-index helpers and masks through `eeprom.c` to initialize per-channel tx power. `mcu.c` uses the extended full-size layout to copy DCOC and TXDPD calibration blobs into MCU requests.

## Risks
The offsets are hardware and firmware ABI. Incorrect offsets or group mapping directly affect RF calibration and transmit power. `mt7615_ext_pa_enabled()` reads from EEPROM data without null checks, so callers must only use it after EEPROM initialization. The full EEPROM size must stay large enough for MT7663 and appended calibration blobs.

## Test/Build Signals
Build signals include successful compilation of EEPROM, MCU, and init sources using these definitions. Runtime signals include correct channel-group power lookup, correct external-PA/TSSI behavior, successful MCU EEPROM upload, and successful DCOC/DPD application when the calibration flags are set.
