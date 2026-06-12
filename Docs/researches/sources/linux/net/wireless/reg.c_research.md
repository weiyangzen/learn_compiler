# Research: sources/linux/net/wireless/reg.c

## Purpose

This file implements cfg80211 regulatory enforcement. It tracks the active global regulatory domain, per-wiphy regulatory domains, pending regulatory hints, beacon hints, indoor state, regulatory database loading, channel flag recomputation, DFS state propagation, and delayed enforcement that disconnects interfaces using channels no longer allowed.

## Important APIs/Data Structures

- Global regulatory state includes `cfg80211_regdomain`, `cfg80211_world_regdom`, `last_request`, `reg_requests_list`, pending/processed beacon lists, `reg_is_indoor`, `regdb`, and cached user regulatory domains.
- `struct regulatory_request` represents core, user, driver, and country-IE hints.
- `world_regdom` is the built-in fallback world regulatory domain.
- Firmware database structures include `fwdb_header`, `fwdb_country`, `fwdb_collection`, `fwdb_rule`, and WMM rule structs.
- Public/exported APIs include `get_wiphy_regdom()`, `reg_get_dfs_region()`, `reg_query_regdb_wmm()`, `freq_reg_info()`, `reg_initiator_name()`, `wiphy_apply_custom_regulatory()`, `regulatory_hint_user()`, `regulatory_hint_indoor()`, `regulatory_netlink_notify()`, `regulatory_hint()`, `regulatory_hint_country_ie()`, `regulatory_hint_disconnect()`, `regulatory_hint_found_beacon()`, `reg_supported_dfs_region()`, `set_regdom()`, `regulatory_set_wiphy_regd()`, `regulatory_set_wiphy_regd_sync()`, `wiphy_regulatory_register()`, `wiphy_regulatory_deregister()`, `cfg80211_get_unii()`, `regulatory_indoor_allowed()`, `regulatory_pre_cac_allowed()`, `regulatory_propagate_dfs_state()`, `regulatory_init()`, and `regulatory_exit()`.

## Control Flow

Initialization creates a faux device for firmware/uevent interaction, assigns the world regulatory domain, initializes the user alpha2 sentinel, loads regulatory database keys when needed, sends a core world hint, and optionally applies the `ieee80211_regdom` module parameter as a user hint.

Hints enter through core/user/driver/country-IE entry points and are appended by `queue_regulatory_request()`. `reg_todo()` runs under RTNL and serializes three queues: regular regulatory hints, beacon hints, and self-managed wiphy hints. Regular hints are processed only when the previous `last_request` is marked processed. `reg_process_hint()` dispatches by initiator to core, user, driver, or country-IE treatment logic. These handlers decide whether to ignore, accept, intersect, or treat the request as already set, then query the regulatory database or CRDA.

Regulatory database loading validates magic/version/signature, validates country/rule/WMM pointer ranges, converts firmware rules into `struct ieee80211_regdomain`, and schedules application through `set_regdom()`. `set_regdom()` verifies the response matches the pending request, applies initiator-specific rules, optionally intersects domains, updates global and/or per-wiphy RCU pointers, recomputes all wiphy channel state, prints/debugs the domain, emits nl80211 regulatory change events, and marks the request processed.

Channel recomputation maps nl80211 regulatory rule flags into `IEEE80211_CHAN_*` flags, computes bandwidth restrictions, DFS CAC times, PSD, antenna gain, and power limits. It handles normal single-rule matches and adjacent-rule cases for channels spanning two regulatory ranges. HT40 flags are recomputed after base regulatory flags. Beacon hints can relax `NO_IR` while world roaming. A delayed work item later validates active interfaces and calls `cfg80211_leave()` if an interface remains on an invalid channel.

Restore and disconnect flows reset regulatory domains to world/cached/user preferences, clear stale country-IE and beacon state, restore custom regulatory channel attributes, and requeue pending hints. DFS propagation copies or updates DFS channel states across wiphys that share a DFS domain and notifies userspace/drivers of radar-related events.

## Dependencies

- Includes Linux core facilities for memory, lists, firmware loading, module parameters, verification/signatures, faux devices, workqueues, RCU, RTNL, spinlocks, and units.
- Includes `<net/cfg80211.h>` and local `"core.h"`, `"reg.h"`, `"rdev-ops.h"`, and `"nl80211.h"`.
- Uses nl80211 event helpers for regulatory changes, beacon hints, and radar notifications.
- Uses rdev operation wrappers for channel queries and CAC termination.
- Depends on cfg80211 helpers such as channel definitions, bandwidth fit checks, DFS state helpers, wiphy iteration, and wireless device leave handling.

## Integration Points

- Userspace integrates through nl80211 regulatory hints, indoor notifications, regulatory database firmware (`regulatory.db` and optional signature), and emitted regulatory change events.
- Drivers integrate through `regulatory_hint()`, custom/self-managed regulatory APIs, `wiphy_regulatory_register()`, regulatory notifiers, and cfg80211 channel lists.
- Other wireless subsystems consume regulatory decisions through channel flags, `freq_reg_info()`, DFS helpers, beacon capability checks, and delayed active-channel enforcement.
- CRDA compatibility remains behind `CONFIG_CFG80211_CRDA_SUPPORT`; firmware database loading is the primary in-kernel path.
- DFS state propagation integrates with radar/CAC event handling and calls `nl80211_radar_notify()`.

## Risks

- The file has complex lifetime rules: regulatory domains and requests are protected by RTNL and/or RCU, while queues use spinlocks. Incorrect locking changes can cause use-after-free or stale regulatory decisions.
- Pending request serialization depends on `last_request->processed`; failure to mark a request processed can stall later hints.
- Regulatory intersections and adjacent-rule channel handling are subtle; small flag or bandwidth changes can make channels too permissive or too restrictive.
- Firmware database pointer validation is security-sensitive because it parses externally loaded binary data.
- Restore paths combine module parameter, cached user domain, world domain, driver domains, beacon hints, and country IE behavior; precedence regressions can be userspace-visible and compliance-sensitive.
- Self-managed wiphys bypass parts of global handling and require careful notifier semantics.

## Test/Build Signals

- Build coverage should include configurations with and without CRDA support, signed regulatory database support, cellular hints, module and built-in builds, and self-managed driver support.
- Firmware tests should cover valid/invalid regulatory.db magic, version, signature, country collection bounds, rule bounds, WMM validation, CAC timeout, and reload behavior.
- Functional regulatory tests should cover core, user, driver, country-IE, cellular, disconnect, indoor, beacon, custom, and self-managed hint flows.
- Channel tests should verify flag mapping, power limits, bandwidth restrictions, HT40 recomputation, adjacent-rule handling, DFS CAC values, PSD, and delayed disconnection from invalid channels.
- Runtime signals include nl80211 regulatory change events, beacon hint events, radar notifications, debug prints from `print_regdomain()`, and forced interface leave after `REG_ENFORCE_GRACE_MS`.
