# Research: sources/linux/drivers/net/wireless/ath/ath9k/eeprom.h

## Purpose

`eeprom.h` is the shared contract for ath9k EEPROM formats and calibration helpers. It defines EEPROM constants, bit fields, packed on-storage layouts for default/4K/AR9287 data, parameter IDs, rate indexes, country/regulatory structures, and the `eeprom_ops` vtable used by hardware setup.

## Important APIs/Data Structures

- Constants cover magic values, EEPROM offsets, CTL modes, operation flags, rf-silent fields, chain power corrections, calibration pier counts, PD gain geometry, and AR9287/4K-specific dimensions.
- `enum eeprom_param` names normalized query keys such as MAC words, regdomain, op caps, rf silent, chain masks, gain types, power table offset, and antenna gains.
- `enum ar5416_rates` indexes the per-rate power table for legacy, CCK, HT20, HT40, duplicate, and extension rates.
- Packed layouts include `base_eep_header`, `modal_eep_header`, `base_eep_header_4k`, `modal_eep_4k_header`, `base_eep_ar9287_header`, `modal_eep_ar9287_header`, calibration pier structs, CTL edge structs, and full `ar5416_eeprom_def`, `ar5416_eeprom_4k`, and `ar9287_eeprom`.
- `struct eeprom_ops` abstracts fill/check/query/dump/board-value/addac/txpower/spur/eepmisc operations.
- Helper prototypes expose common interpolation, NVRAM, power, and PDADC functions implemented in `eeprom.c`.

## Control Flow

The header does not execute logic but shapes the EEPROM flow: hardware init selects an `eeprom_ops`, fills one of the packed maps into `ah->eeprom`, validates and endian-corrects it, then later queries parameters and programs board values or TX power through the vtable.

## Dependencies

It includes `../ath.h`, cfg80211, and `ar9003_eeprom.h`, and assumes ath9k hardware/channel types from surrounding headers. Packed layouts use Linux fixed-width and endian-annotated types. Register and revision predicates are referenced by macros such as `EEP_RFSILENT_GPIO_SEL` and `OLC_FOR_AR9280_20_LATER`.

## Integration Points

All files in this EEPROM group depend on these constants and layouts. Higher ath9k code integrates through `ah->eep_ops`, `ath9k_hw_eeprom_init`, `ath9k_hw_fbin2freq`, and `ar5416_get_ntxchains`. Debugfs EEPROM dumps and regulatory setup depend on this header for stable field interpretation.

## Risks

Packed on-media structures are ABI-like: changing field order, widths, or endian annotations would corrupt EEPROM interpretation. The header contains duplicated enum/extern entries (`EEP_CHAIN_MASK_REDUCE` and `eep_ar9287_ops`), which is harmless semantically only if the compiler accepts the surrounding code. Bitfield layout in 4K modal data is conditional on host bitfield endianness and must match storage expectations.

## Test/Build Signals

Build signals include clean compilation with endian/sparse checks and all EEPROM backends resolving `eeprom_ops`. Runtime signals are correct debugfs EEPROM dumps, stable MAC/regdomain extraction, and successful TX power programming for default, 4K, AR9287, and AR9300-selected paths.
