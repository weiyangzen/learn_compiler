# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/eeprom.c

## Purpose
This file loads and validates MT7915-family EEPROM data, selects default EEPROM images when hardware data is invalid, loads pre-calibration data, derives band/path/NSS capabilities, computes target power and rate deltas, and exposes background radar capability checks.

## Important APIs/data structures
- Module parameter `enable_6ghz` selects 6 GHz instead of 5 GHz when hardware EEPROM advertises a shared 5/6 GHz option.
- `mt7915_eeprom_init()` is the main load/validate/fallback/parse entry point.
- `mt7915_eeprom_load()` uses `mt76_eeprom_init()` and falls back to efuse block reads via MCU when needed.
- `mt7915_eeprom_load_default()` requests a chip/SKU-specific default firmware EEPROM image.
- `mt7915_eeprom_parse_hw_cap()` sets band capabilities, chainmask, antenna mask, aggregate chainmask, and chainshift.
- `mt7915_eeprom_get_target_power()` and `mt7915_eeprom_get_power_delta()` derive per-channel power values.
- `mt7915_eeprom_has_background_radar()` checks chip/SKU support for background radar.

## Control flow
EEPROM init tries normal EEPROM setup, treating invalid data as a reason to load a default binary. It then attempts pre-calibration data load, parses main PHY capabilities, copies the primary MAC address, and applies mt76 EEPROM overrides. Band parsing handles old MT7915 band selectors and newer v2 selectors, optionally rewriting 5/6 GHz selection and forcing buffer mode. Hardware capability parsing reads path/NSS fields, clamps invalid values, handles DBDC-specific stream fields, and updates masks. Power lookups branch by band and ADIE/chip family to choose the correct EEPROM offsets and channel group.

## Dependencies
It includes `linux/firmware.h`, `linux/moduleparam.h`, `mt7915.h`, and `eeprom.h`. It depends on mt76 EEPROM helpers, OF MTD/NVMEM data helpers, MCU EEPROM access, default firmware names, chip/SKU helpers, cfg80211 band/channel definitions, and bitfield helpers.

## Integration points
`init.c` calls `mt7915_eeprom_init()` during hardware bring-up and later uses parsed capabilities for wiphy setup and TX power initialization. `debugfs.c` uses background radar capability checks. `mcu.c` and regulatory/power code depend on parsed EEPROM and pre-calibration data.

## Risks
Default EEPROM fallback is necessary for invalid efuse but can mask hardware-data problems. The `enable_6ghz` parameter mutates EEPROM band selection in memory and forces flash/buffer mode, so capability exposure depends on module configuration. Chainmask/chainshift updates affect multi-band PHY mapping; wrong order would break DBDC operation. Power offsets vary by chip family and channel group, creating regulatory risk if misindexed.

## Test/build signals
Build should resolve default firmware names and MCU EEPROM helpers. Runtime signals include valid chip ID checks, fallback warning only when expected, correct 2/5/6 GHz capability exposure, valid MAC address after override, successful pre-cal load when present, and sane channel max power values in regulatory data.
