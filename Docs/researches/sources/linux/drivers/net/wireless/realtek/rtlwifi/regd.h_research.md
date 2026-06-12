# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/regd.h

## Purpose
`regd.h` declares rtlwifi regulatory-domain enums, country mapping structure, compatibility channel-flag aliases, and the regulatory initialization/notifier APIs.

## Important APIs/Data Structures
- Compatibility macros map `IEEE80211_CHAN_NO_IBSS` and `IEEE80211_CHAN_PASSIVE_SCAN` to `IEEE80211_CHAN_NO_IR`.
- `struct country_code_to_enum_rd` binds a Realtek country-code enum value to an ISO alpha2 string.
- `enum country_code_type_t` lists FCC, IC, ETSI, country variants, Japan variants, global/world-wide domains, and the max sentinel.
- `rtl_regd_init()` initializes a wiphy with rtlwifi regulatory data.
- `rtl_reg_notifier()` applies updates for cfg80211 regulatory requests.

## Control Flow
The header has no runtime flow. It provides the definitions used by `regd.c`.

## Dependencies
The APIs reference `struct ieee80211_hw`, `struct wiphy`, and `struct regulatory_request` from mac80211/cfg80211.

## Integration Points
- Included by `regd.c` and hardware/core initialization code that invokes regulatory setup.
- The enum values must align with `regd.c` country tables and channel-plan conversion.

## Risks
- Adding country codes requires updating both this enum and the mapping/selection logic in `regd.c`.
- Compatibility aliases may hide differences between old and new kernel regulatory flag names.

## Test/Build Signals
- Compile errors here usually indicate cfg80211 API changes or mismatches with `regd.c`.
- Runtime validation is successful `rtl_regd_init()` and correct wiphy channel flags.
