# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/eeprom.h

## Purpose
This header defines EEPROM offsets, calibration sizes, band/SKU enums, power-rate group metadata, and inline helper logic for MT7915-family EEPROM interpretation.

## Important APIs/data structures
- `struct cal_data` describes count plus offsets for calibration chunks.
- `enum mt7915_eeprom_field` enumerates EEPROM offsets for chip ID, versions, MAC addresses, Wi-Fi config, rate deltas, target powers, ADIE version, maximum sizes, and precal regions.
- Calibration macros define group and DPD sizes for MT7915, MT7916, MT7975/7976, MT7981, and 6 GHz variants.
- Band and ADIE enums describe SKU and band selector values.
- `enum mt7915_sku_rate_group` and `mt7915_sku_group_len[]` define TX power SKU grouping.
- Inline helpers calculate 5 GHz and 6 GHz channel groups, TSSI enablement, group calibration size, and DPD size.

## Control flow
Most logic is inline and read-only. Channel-group helpers map channel numbers to EEPROM power/calibration groups, with a separate layout for 7976-like devices. `mt7915_tssi_enabled()` selects the correct Wi-Fi config byte and bit by band and DBDC state. Calibration-size helpers branch by chip and ADIE selection to return the correct memory length for pre-calibration loading.

## Dependencies
The header includes `mt7915.h` and uses Linux bit macros, cfg80211 band constants, chip helpers (`is_mt7915`, `is_mt7916`, `is_mt7981`), and `mt7915_check_adie()`. It exports `mt7915_sku_group_len[]` implemented in `eeprom.c`.

## Integration points
`eeprom.c` uses the offsets and helpers to load EEPROM, parse capabilities, and compute power. `init.c`, `debugfs.c`, and MCU/power paths consume SKU group lengths and calibration size decisions indirectly through EEPROM parsing and TX power controls.

## Risks
EEPROM offsets are hardware ABI constants; accidental changes break parsing. Calibration size calculations determine allocation and MTD/NVMEM read lengths, so a wrong size can truncate or over-read pre-calibration data. TSSI bit selection differs for MT7981 and DBDC, making chip-specific conditions important.

## Test/build signals
Build should compile all inline helpers for supported chips. Runtime signals include correct pre-cal allocation sizes, target-power channel grouping across 2/5/6 GHz, TSSI enablement matching EEPROM bits, and debug/MCU power table sizes matching `mt7915_sku_group_len[]`.
