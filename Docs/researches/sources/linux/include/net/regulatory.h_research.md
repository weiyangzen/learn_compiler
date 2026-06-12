# Research: sources/linux/include/net/regulatory.h

## Purpose
Defines cfg80211 regulatory request state, regulatory flags, frequency/power/WMM rule structures, and regulatory-domain construction macros.

## Important APIs/Data Structures
`enum environment_cap`, `struct regulatory_request`, `enum ieee80211_regulatory_flags`, `struct ieee80211_freq_range`, `struct ieee80211_power_rule`, `struct ieee80211_wmm_rule`, `struct ieee80211_reg_rule`, `struct ieee80211_regdomain`, `REG_RULE_EXT`, and `REG_RULE`.

Source inventory: 9 structs, 7 enums, 0 callback typedefs, 2 macros, and 0 function declarations or inline helpers. Representative structs: `regulatory_request`, `rcu_head`, `list_head`, `ieee80211_freq_range`, `ieee80211_power_rule`, `ieee80211_wmm_ac`, `ieee80211_wmm_rule`, `ieee80211_reg_rule`, plus 1 more. Representative enums: `environment_cap`, `nl80211_reg_initiator`, `nl80211_user_reg_hint_type`, `nl80211_dfs_regions`, `ieee80211_regulatory_flags`. Representative macros: `REG_RULE_EXT`, `REG_RULE`. Representative functions/helpers: none found in this header.

## Control Flow
Regulatory code records incoming hints, classifies country/DFS/environment information, builds rule tables, and applies or intersects regulatory domains under RCU-managed lifetimes.

## Dependencies
The header includes `<linux/ieee80211.h>`, `<linux/nl80211.h>`, `<linux/rcupdate.h>`. Its include guard is `__NET_REGULATORY_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Shared by cfg80211, wireless drivers, nl80211 regulatory events, country IE processing, DFS region handling, and channel/power validation.

## Risks
Regulatory flags encode policy constraints and incompatible combinations. Alpha2 codes, RCU freeing, WMM rule presence, and frequency/power units must remain exact for legal compliance.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/regulatory.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
