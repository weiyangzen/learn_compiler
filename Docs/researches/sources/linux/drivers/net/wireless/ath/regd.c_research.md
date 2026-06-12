# Research: sources/linux/drivers/net/wireless/ath/regd.c

## Purpose
`regd.c` implements shared Atheros regulatory-domain initialization and notifier handling. It maps EEPROM regulatory/country codes to cfg80211 regulatory domains, applies world-domain channel restrictions, radar/no-IR flags, dynamic country updates, and CTL lookup.

## Important APIs and Data Structures
Exported APIs are `ath_is_world_regd()`, `ath_is_49ghz_allowed()`, `ath_regd_find_country_by_name()`, `ath_reg_notifier_apply()`, `ath_regd_init()`, and `ath_regd_get_band_ctl()`. Important structures include `struct ath_regulatory`, `struct ieee80211_regdomain`, `struct regulatory_request`, `struct reg_dmn_pair_mapping`, and `struct country_code_to_enum_rd`.

## Control Flow
Initialization sanitizes EEPROM regulatory data, validates it against `allCountries` or `regDomainPairs`, derives country and regpair, stores alpha2, copies world state if needed, installs a wiphy notifier, applies a custom world regulatory domain, and then applies radar/world flags. The notifier always reapplies radar flags, restores original world state for core requests when appropriate, and optionally applies dynamic country changes for user or country-IE requests. Helper flows clear or force `NO_IR` on specific 2.4 GHz channels and mark DFS radar ranges on 5 GHz channels.

## Dependencies
The file depends on cfg80211/mac80211 regulatory APIs, `regd.h`, and `regd_common.h`. It uses kernel config gates `CONFIG_ATH_REG_DYNAMIC_USER_CERT_TESTING` and `CONFIG_ATH_REG_DYNAMIC_USER_REG_HINTS`.

## Integration Points
Ath drivers call `ath_regd_init()` during wiphy setup and call `ath_reg_notifier_apply()` from their regulatory notifier. TX power/CTL logic calls `ath_regd_get_band_ctl()`. DFS region from cfg80211 requests feeds both regulatory flags and radar detector domain selection elsewhere.

## Risks
Regulatory logic is policy-sensitive and must avoid enabling initiating radiation where disallowed. Dynamic user hints are intentionally restricted for US/Japan and depend on config. Country/regpair tables in `regd_common.h` must remain consistent with this logic. This snapshot contains apparent syntax anomalies, including a duplicated opening brace in `ath_is_radar_freq()` and duplicated text in a printk string, so compile and static checks are necessary.

## Test and Build Signals
Build with cfg80211 regulatory support and ath dynamic-reg configs both enabled and disabled. Tests should cover world SKU mappings, invalid EEPROM codes, country-code EEPROMs, user and country-IE hints, India radar range special case, 2.4 GHz channel 12/13 IR flags, DFS radar marking, and `ath_regd_get_band_ctl()` for 2 GHz/5 GHz/default DFS regions.
