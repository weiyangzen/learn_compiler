# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/eeprom.c

## Purpose
This file performs MT7603/MT7628 EEPROM and efuse initialization. It loads board calibration data, optionally merges efuse calibration into EEPROM data, derives MAC address and antenna/chain capabilities, and applies OF MAC overrides.

## Important APIs/Data Structures
- `mt7603_efuse_read()` reads 16-byte efuse rows through efuse control/data registers.
- `mt7603_efuse_init()` allocates `dev->mt76.otp` and reads the full 1024-byte efuse image when present.
- `mt7603_apply_cal_free_data()` merges selected efuse calibration bytes into EEPROM when `mediatek,eeprom-merge-otp` is set.
- `mt7603_check_eeprom()` validates expected chip IDs.
- `mt7603_eeprom_init()` is the exported chip initialization entry point.

## Control Flow
`mt7603_eeprom_init()` first calls common `mt76_eeprom_init()` and then reads efuse. If OTP exists and EEPROM is valid, selected calibration-free fields are merged; otherwise the OTP image replaces EEPROM data. The function then marks 2 GHz capability, copies the MAC address, computes antenna mask from EEPROM path fields or MT7688 detection, sets the chainmask, and calls `mt76_eeprom_override()`.

## Dependencies
It depends on common EEPROM helpers, OF property access, unaligned endian helpers, efuse register definitions, chip ID/revision helpers, and field definitions from `eeprom.h`.

## Integration Points
`init.c` calls `mt7603_eeprom_init()` before DMA/MCU/radio initialization. The resulting EEPROM blob feeds MCU efuse-buffer mode, TX power setup, RSSI offsets, and channel/power capability setup.

## Risks
Efuse reads can time out or return all-ones invalid rows. Incorrect merge policy can overwrite board-specific EEPROM values. MT7688 detection reads a raw efuse register bit, so register mapping must be valid before this code runs.

## Test/Build Signals
Runtime signals include a valid 1024-byte EEPROM blob, correct chip ID acceptance, stable MAC address, expected 1SS/2SS antenna mask, optional OTP debugfs data, and successful subsequent MCU EEPROM upload.
