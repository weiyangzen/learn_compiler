# Research: sources/linux/drivers/net/wireless/ath/ath9k/eeprom_def.c

## Purpose

`eeprom_def.c` implements the default AR5416-family EEPROM backend for multi-band, up-to-three-chain ath9k hardware. It reads and validates the default EEPROM layout, exposes normalized EEPROM parameters, programs board modal values and ADDAC settings, calculates PDADC calibration tables, enforces CTL/regulatory limits, and writes per-rate TX powers.

## Important APIs/Data Structures

- `SIZE_EEPROM_DEF` sizes `struct ar5416_eeprom_def`.
- Fill helpers read from EEPROM start location `0x100` or through the USB multi-read helper.
- `ath9k_hw_def_check_eeprom` validates byte order, checksum, version, swaps base/modal fields, and applies AR9280/USB fixups.
- `ath9k_hw_def_get_eeprom` maps `enum eeprom_param` to default base/modal fields with EEPROM revision gates.
- `ath9k_hw_def_set_board_values` writes antenna switch, IQ correction, gain, analog OB/DB, XPA, CCA, RF timing, and chain controls.
- `ath9k_hw_def_set_addac` adjusts ADDAC initialization for XPA bias level on supported revisions.
- `ath9k_hw_set_def_power_cal_table` generates or open-loop synthesizes PDADC tables and writes per-chain calibration registers.
- `ath9k_hw_set_def_power_per_rate_table` builds the per-rate power table for 2GHz/5GHz and HT20/HT40 under CTL limits.
- `ath9k_hw_def_set_txpower` writes rate-power registers, power subtraction fields, and TPC state.
- `eep_def_ops` exports the backend.

## Control Flow

After fill and validation, channel reset chooses modal header index by band and programs board values. TX power setup interpolates target powers for the active band and extension channel, applies regulatory CTL edge caps and scaled power limits, generates calibration PDADC data per active chain, updates regulatory max power, and writes packed rate-power registers unless called in test mode.

## Dependencies

This file depends on `hw.h`, `ar9002_phy.h`, unaligned helpers, default EEPROM structs/constants from `eeprom.h`, common helpers in `eeprom.c`, and register definitions for AR5008/AR9002 PHY and analog blocks. It uses common debug dump macros under `CONFIG_ATH9K_COMMON_DEBUG`.

## Integration Points

`ath9k_hw_eeprom_init` selects `eep_def_ops` for older non-4K, non-AR9287, non-AR9300 hardware. It integrates with USB fill paths, debugfs EEPROM dump helpers, channel reset, regulatory TX power calculation, spur handling, and hardware-specific AR9280 open-loop power control.

## Risks

This source snapshot includes malformed duplicate or missing-brace-looking code in the debug fallback and HT40 branch area, which should be treated as a compile risk. The implementation is sensitive to band/modal index conventions: default modal header index is selected by `IS_CHAN_2GHZ(chan)`, while parameter reads use fixed indexes for 2GHz/5GHz fields. Chainmask remapping for mask `5` and power-table offset shifts are high-risk calibration details.

## Test/Build Signals

Build signals are clean compilation across debug and non-debug configs and no endian warnings in swap paths. Runtime signals include valid checksum/version, debugfs base/modal dumps for both bands, stable register programming on 1/2/3-chain devices, correct regulatory max power after chain correction, and successful 2GHz/5GHz HT20/HT40 TX power setup.
