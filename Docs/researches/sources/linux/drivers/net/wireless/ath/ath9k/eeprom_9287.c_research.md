# Research: sources/linux/drivers/net/wireless/ath/ath9k/eeprom_9287.c

## Purpose

`eeprom_9287.c` implements `eeprom_ops` for AR9287 two-chain 2GHz EEPROM data. It handles AR9287-specific fill offsets, validation, parameter access, optional open-loop power control, closed-loop PDADC programming, board modal register programming, spur lookup, and per-rate TX power setup.

## Important APIs/Data Structures

- `SIZE_EEPROM_AR9287` sizes `struct ar9287_eeprom`.
- Fill helpers read from `AR9287_EEP_START_LOC` on normal buses or `AR9287_HTC_EEP_START_LOC` for USB/HTC devices.
- `ath9k_hw_ar9287_check_eeprom` uses common byte-swap/checksum/version helpers and swaps AR9287 modal/base fields.
- `ath9k_hw_ar9287_get_eeprom` exposes normalized values including device type, open-loop power control, temperature slopes, and antenna gain.
- `ar9287_eeprom_get_tx_gain_index` and `ar9287_eeprom_olpc_set_pdadcs` support open-loop power control.
- `ath9k_hw_set_ar9287_power_cal_table` configures PD gains, OLPC or PDADC tables, and per-chain calibration offsets.
- `ath9k_hw_set_ar9287_power_per_rate_table` derives 2GHz CCK/OFDM/HT rate powers under regulatory CTL constraints.
- `ath9k_hw_ar9287_set_board_values` programs two chain antenna/gain/IQ/timing/RF bias values.
- `eep_ar9287_ops` exports the backend.

## Control Flow

Initialization fills `ah->eeprom.map9287`, validates checksum/version/endian fields, then channel setup calls board and TX-power hooks. TX power setup builds a rates array from target powers and CTL edges, programs calibration using either OLPC reference powers or generated PDADC values, updates regulatory max power, and writes PHY rate-power registers unless running in test mode.

## Dependencies

The file depends on `hw.h`, `ar9002_phy.h`, unaligned helpers, AR9287 constants/layouts from `eeprom.h`, common interpolation and PDADC helpers from `eeprom.c`, and register definitions for AR9287 analog/PHY blocks. It is selected by silicon revision through `ath9k_hw_eeprom_init`.

## Integration Points

AR9287 PCI/USB hardware integrates through this backend. HTC USB devices specifically use the alternate EEPROM start offset. Channel reset uses `.set_board_values`; power/regulatory code uses `.set_txpower`; debugfs EEPROM dump code uses `.dump_eeprom`; spur mitigation uses `.get_spur_channel`.

## Risks

This source snapshot contains malformed duplicate code in the spur-channel swap block, a duplicated `numCtlModes` declaration, and a duplicated expression line in an HT20 rate register write, all of which are likely compile blockers. Runtime risks include selecting the wrong open-loop versus closed-loop calibration interpretation of the unioned calibration data and applying power-table offsets incorrectly across chains.

## Test/Build Signals

Build must first prove the AR9287 backend compiles cleanly. Runtime signals include successful firmware/USB AR9287 EEPROM fill at the HTC offset, valid checksum/version logs, correct debugfs dumps, stable two-chain rate power programming, and correct behavior for devices with `EEP_OL_PWRCTRL` set and unset.
