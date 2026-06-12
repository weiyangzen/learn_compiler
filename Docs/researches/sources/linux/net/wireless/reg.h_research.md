# Research: sources/linux/net/wireless/reg.h

## Purpose

This header declares the internal cfg80211 regulatory interface shared by the wireless core. It exposes regulatory-domain state, hint entry points, wiphy registration hooks, DFS helpers, database reload/query helpers, and channel enforcement scheduling used by `reg.c` and other cfg80211 files.

## Important APIs/Data Structures

- `enum ieee80211_regd_source` identifies regulatory domain sources: internal database, CRDA, or cached domain.
- `cfg80211_regdomain` is the RCU-protected global regulatory domain pointer.
- Validation/query APIs include `reg_is_valid_request()`, `is_world_regdom()`, `reg_supported_dfs_region()`, `reg_get_dfs_region()`, `reg_get_max_bandwidth()`, `reg_last_request_cell_base()`, `cfg80211_get_unii()`, `regulatory_indoor_allowed()`, `regulatory_pre_cac_allowed()`, and `reg_dfs_domain_same()`.
- Hint APIs include `regulatory_hint_user()`, `regulatory_hint_indoor()`, `regulatory_netlink_notify()`, `regulatory_hint_found_beacon()`, `regulatory_hint_country_ie()`, and `regulatory_hint_disconnect()`.
- Lifecycle APIs include `wiphy_regulatory_register()`, `wiphy_regulatory_deregister()`, `regulatory_init()`, and `regulatory_exit()`.
- Domain application APIs include `set_regdom()`, `reg_reload_regdb()`, and `reg_check_channels()`.
- DFS propagation is declared through `regulatory_propagate_dfs_state()`.
- Certificate arrays for shipped and extra regulatory database keys are declared for signed database verification.

## Control Flow

The header itself contains declarations and documentation, not implementation. The intended control flow is that cfg80211 initialization calls `regulatory_init()`, wiphys call registration/deregistration hooks as they appear and disappear, hints are submitted through the regulatory hint APIs, database responses are applied through `set_regdom()`, and channel enforcement can be scheduled through `reg_check_channels()`.

Disconnect and beacon/country-IE hint declarations show the two main dynamic update paths after initialization: scan/connection-derived information can temporarily relax or refine regulatory state, while disconnect restores stale enhancements. DFS helpers allow radar state changes on one wiphy to propagate to compatible wiphys.

## Dependencies

- Includes `<net/cfg80211.h>` for wiphy, channel, regulatory-domain, radar, DFS, and nl80211 enum types.
- Relies on RCU conventions for `cfg80211_regdomain`.
- Public comments refer to nl80211 user hint types, bands, country IE formats, and DFS/radar events.
- Signature certificate arrays are consumed by regulatory database verification code when signed database support is configured.

## Integration Points

- `reg.c` is the primary implementation of this contract.
- Other cfg80211 components include this header to query current regulatory status, submit hints, schedule enforcement, or respond to DFS/radar changes.
- Drivers interact indirectly through cfg80211 exported functions declared here or through related exported symbols in `reg.c`.
- Userspace effects are mediated by nl80211 command handlers that call these functions and by nl80211 notifications sent from the implementation.

## Risks

- Because this is an internal header, incorrect declaration changes can break many cfg80211 compilation units.
- The documented semantics around disconnect restore, beacon hints, and country IE precedence are compliance-sensitive; implementation changes must preserve these contracts.
- `set_regdom()` requires callers to pass allocated regulatory domains and a correct source; ownership expectations must remain clear.
- RCU-protected global state requires readers to use the right locking or RCU protection even though this header can only document the pointer.

## Test/Build Signals

- Build coverage across cfg80211 should catch declaration/definition mismatches.
- Regulatory behavior tests should exercise every public hint path declared here and confirm nl80211-visible results.
- DFS propagation tests should verify `reg_dfs_domain_same()` and `regulatory_propagate_dfs_state()` interactions across multiple wiphys.
- Database reload tests should call `reg_reload_regdb()` and ensure `set_regdom()` applies only valid pending requests.
