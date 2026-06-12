# Research: sources/linux/drivers/net/wireless/ath/regd_common.h

## Purpose
`regd_common.h` is the static regulatory mapping database used by ath regulatory code. It maps Atheros regulatory domain enum values to CTL pairs and country codes to regulatory-domain enum values and ISO alpha2 strings.

## Important APIs and Data Structures
The header defines `enum EnumRd`, static `regDomainPairs[]`, and static `allCountries[]`. The arrays use `struct reg_dmn_pair_mapping` and `struct country_code_to_enum_rd` from `ath.h`/`regd.h` context.

## Control Flow
There is no executable flow. `regd.c` iterates these arrays to validate EEPROM regulatory data, translate country codes and regpair IDs, find ISO alpha2 values, and return CTL values per band.

## Dependencies
The header expects CTL constants and country code constants from `regd.h`, plus `struct reg_dmn_pair_mapping` from the ath common definitions. It is included by `regd.c`.

## Integration Points
`ath_regd_is_eeprom_valid()`, `ath_regd_find_country()`, `ath_regd_find_country_by_rd()`, `ath_get_regpair()`, and `ath_regd_find_country_by_name()` all depend on these tables.

## Risks
This is regulatory data; incorrect mappings can affect legal channel and power behavior. Because arrays are `static` in a header, including it in multiple translation units would duplicate data, so it should remain narrowly included. Manual table updates risk duplicate alpha2 or missing country variants.

## Test and Build Signals
Build signal is clean compilation when included by `regd.c`. Validation should cover representative FCC, ETSI, MKK, world, default, debug, and invalid codes, plus lookup by alpha2 for countries with multiple domain variants.
