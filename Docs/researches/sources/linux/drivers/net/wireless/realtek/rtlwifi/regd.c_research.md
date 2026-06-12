# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/regd.c

## Purpose
`regd.c` implements rtlwifi regulatory-domain selection and notifier behavior. It maps EFUSE channel plans to country-code enums, selects custom cfg80211 regulatory domains, and adjusts channel flags for radar, beaconing, and active scan behavior.

## Important APIs/Data Structures
- `all_countries[]` maps rtlwifi country-code enums to ISO alpha2 strings.
- Static `struct ieee80211_regdomain` instances represent supported rule sets: channels 1-11, 12-13, 14, 5 GHz without midband, 60/64 behavior, and all-5G variants.
- `_rtl_is_radar_freq()` identifies 5260-5700 MHz DFS/radar range.
- `_rtl_regdomain_select()` selects a regdomain from `struct rtl_regulatory.country_code`.
- `channel_plan_to_country_code()` maps EFUSE channel plan bytes to country-code enums.
- Public APIs are `rtl_regd_init()` and `rtl_reg_notifier()`.

## Control Flow
Initialization reads `rtlpriv->efuse.channel_plan`, converts it to a country code, falls back to world-wide 13 on invalid data, stores alpha2, installs the notifier, marks the wiphy as custom regulatory, applies the selected custom regdomain, and applies radar/world flag adjustments.

Notifier handling always applies radar flags. For country-IE initiated regulatory changes, it also applies beaconing and active-scan adjustments based on country rules. Active scan on channels 12 and 13 is enabled for selected domains unless a country IE rule requires passive scan.

## Dependencies
The file depends on `wifi.h`, `regd.h`, cfg80211 regulatory APIs such as `REG_RULE`, `wiphy_apply_custom_regulatory()`, `freq_reg_info()`, wiphy bands/channels, and channel flags aliased in `regd.h`.

## Integration Points
- Hardware initialization calls `rtl_regd_init()` after EFUSE channel plan is known.
- mac80211/cfg80211 call `rtl_reg_notifier()` through the wiphy notifier pointer.
- Channel availability affects scan, AP/IBSS capability, and channel switching in `core.c`.

## Risks
- Regulatory logic is compliance-sensitive; incorrect channel plan mapping can enable active scanning or 5 GHz operation where not allowed.
- The code aliases older `IEEE80211_CHAN_NO_IBSS` and `IEEE80211_CHAN_PASSIVE_SCAN` names to `IEEE80211_CHAN_NO_IR`, so semantics depend on kernel API compatibility.
- DFS/radar flags are always applied to the 5260-5700 MHz range regardless of selected custom regdomain.

## Test/Build Signals
- Build validates cfg80211 regulatory API compatibility.
- Runtime signals include debug logs for EEPROM regdomain/channel plan, alpha2 selection, custom regulatory application, and channel flags visible through `iw list`.
