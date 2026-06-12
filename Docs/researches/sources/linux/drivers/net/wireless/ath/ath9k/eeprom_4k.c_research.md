# Research: sources/linux/drivers/net/wireless/ath/ath9k/eeprom_4k.c

## Purpose

`eeprom_4k.c` implements `eeprom_ops` for the compact 4K EEPROM layout used by single-chain AR9285/AR9271-style hardware. It fills and validates the 4K map, exposes EEPROM parameters, dumps debug data, programs modal board values, builds PDADC calibration tables, and writes per-rate TX power registers.

## Important APIs/Data Structures

- `SIZE_EEPROM_4K` sizes `struct ar5416_eeprom_4k` in 16-bit words.
- Fill helpers read from NVRAM start location 64 or through the USB register-based fill path.
- `ath9k_hw_4k_check_eeprom` performs common byte-swap, checksum, selective field swapping, and version validation.
- `ath9k_hw_4k_get_eeprom` maps normalized `enum eeprom_param` requests to 4K base/modal fields.
- `ath9k_hw_set_4k_power_cal_table` programs PD gain registers and PDADC tables for the single TX chain.
- `ath9k_hw_set_4k_power_per_rate_table` interpolates 2GHz CCK/OFDM/HT powers and applies CTL edge limits.
- `ath9k_hw_4k_set_txpower` writes `AR_PHY_POWER_TX_RATE*` registers and optional TPC initialization.
- `ath9k_hw_4k_set_board_values` writes antenna, gain, OB/DB, timing, CCA, diversity, and smart-antenna scale values.
- `eep_4k_ops` exports the backend.

## Control Flow

The backend fills `ah->eeprom.map4k`, validates it, then later receives channel-specific calls. Board-value programming selects the 2GHz modal header, configures the single chain, applies version-gated antenna diversity and bias fields, and writes PHY/RF controls. TX power programming first builds a rate array from target powers and CTL constraints, programs calibration PDADC values, records max regulatory power, and finally writes packed rate-power registers unless in test mode.

## Dependencies

This file depends on `hw.h`, `ar9002_phy.h`, unaligned little-endian helpers, common EEPROM helpers from `eeprom.c`, and 4K structs/constants from `eeprom.h`. It also uses register macros, silicon revision predicates for AR9271/AR9285 behavior, and common debug dump macros when `CONFIG_ATH9K_COMMON_DEBUG` is set.

## Integration Points

`ath9k_hw_eeprom_init` selects `eep_4k_ops` for AR9285 or AR9271 revisions. USB devices use `ath9k_hw_usb_gen_fill_eeprom`; non-USB devices use `ath9k_hw_nvram_read`. Hardware channel reset and power setup integrate through `.set_board_values`, `.set_txpower`, `.get_spur_channel`, and `.get_eeprom`.

## Risks

This source snapshot contains malformed duplicate lines in `ath9k_hw_4k_check_eeprom` around the spur-channel swap loop, which is a direct compile risk. Calibration logic assumes one chain and valid 2GHz calibration piers; bad xpdGain masks could underflow `numXpdGain - 1`. Version-gated bitfields for OB/DB and antenna diversity are easy to misinterpret across EEPROM revisions.

## Test/Build Signals

The first build signal is whether this file compiles despite the duplicated spur loop. Runtime signals include successful checksum/version validation, readable debugfs base/modal dumps, correct LED/radio operation on AR9271/AR9285 USB devices, valid PDADC debug traces, and sane TX power limits on 2GHz HT20/HT40 channels.
