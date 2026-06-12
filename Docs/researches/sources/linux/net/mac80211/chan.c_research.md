# Research: sources/linux/net/mac80211/chan.c

## Purpose
`chan.c` implements mac80211 channel-context lifetime and assignment logic. It decides whether a link can share an existing channel context, needs a new context, or must reserve a replacement context for channel switch and multi-link operation. It also recalculates derived channel-context state such as minimum required bandwidth, radar enablement, RX chain requirements, AP VLAN channel inheritance, and exported channel-context iteration for drivers.

## Important APIs/Data Structures
The central private object is `struct ieee80211_chanctx`, exposed to drivers through `struct ieee80211_chanctx_conf`. Per-link channel requests live in `struct ieee80211_chan_req`, with operational and AP chandefs. `struct ieee80211_chanctx_user_iter` abstracts users of a context across assigned links, reserved links, and NAN scheduled channels. Public-ish entry points include `ieee80211_find_or_create_chanctx()`, `_ieee80211_link_use_channel()`, `ieee80211_link_reserve_chanctx()`, `ieee80211_link_use_reserved_context()`, `ieee80211_link_change_chanreq()`, `ieee80211_link_release_channel()`, `ieee80211_recalc_chanctx_chantype()`, `ieee80211_recalc_smps_chanctx()`, and the exported `ieee80211_iter_chan_contexts_atomic()` / `_mtx()` helpers.

## Control Flow
Normal channel use starts with `_ieee80211_link_use_channel()`: validate DFS and interface combinations, release the old context outside reconfig, find or create a compatible context, copy the request to the link, assign the context through `drv_assign_vif_chanctx()`, then recalculate SMPS and radar state. Compatibility is checked by walking current and reserved users and reducing requests through `cfg80211_chandef_compatible()`. Reserved channel switching starts with `ieee80211_link_reserve_chanctx()`, which may share a reservation context, allocate a new context, or allocate a replacement context linked to an old one. `ieee80211_link_use_reserved_context()` marks the reservation ready and either performs a direct assign/reassign or invokes `ieee80211_vif_use_reserved_switch()` to atomically switch multiple VIFs and contexts.

## Dependencies
This file depends heavily on cfg80211 chandef helpers, DFS checks, radio constraints, and interface-combination validation. Driver callbacks are invoked through `driver-ops.h` wrappers for add/remove/change/assign/unassign/switch chanctx. It uses RCU for channel-context pointers, the wiphy mutex for mutation, rate-control updates when bandwidth changes, and AP VLAN lists to mirror AP channel-context state.

## Integration Points
Drivers observe channel contexts through `drv_add_chanctx()`, `drv_remove_chanctx()`, `drv_change_chanctx()`, `drv_assign_vif_chanctx()`, `drv_unassign_vif_chanctx()`, and `drv_switch_vif_chanctx()`. MLME/channel switch paths use the reservation completion callback to queue CSA finalization work. AP VLAN setup uses `ieee80211_link_copy_chanctx_to_vlans()` and `ieee80211_link_vlan_copy_chanctx()`. External drivers can iterate active driver-present contexts via the two exported iterator functions.

## Risks
The reservation path has complex replacement-state invariants (`REPLACE_NONE`, `WILL_BE_REPLACED`, `REPLACES_OTHER`) and multiple rollback paths, so missed refcount or `reserved_chanctx` cleanup can leak contexts or stop the wrong interface. Width recalculation mutates station bandwidth and rate control before/after driver callbacks, so ordering regressions can expose inconsistent bandwidth to drivers. AP VLAN channel-context copying deliberately relies on the AP context still being valid while clearing, making call order important. Multi-radio selection depends on `wdev.radio_mask` and `cfg80211_radio_chandef_valid()`, so invalid masks surface as `-EBUSY`.

## Test/Build Signals
Build coverage should include `CONFIG_MAC80211`, MLO-capable builds, and drivers with and without `switch_vif_chanctx`. Useful runtime signals are successful association/channel switch, DFS radar enablement changes, AP VLAN operation, NAN scheduled channels, and no WARNs from the many reservation and replacement-state checks. Exported iterator users should only see contexts with `driver_present` set.
