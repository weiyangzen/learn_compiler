# Research: sources/linux/net/mac80211/link.c

## Purpose

`link.c` implements mac80211 MLO link management for virtual interfaces. It creates, initializes, tears down, activates, deactivates, and synchronizes per-link `ieee80211_link_data` and `ieee80211_bss_conf` state, including AP VLAN propagation and active-link switching for station interfaces.

## Important APIs/Data Structures

- `struct ieee80211_link_data` and `struct ieee80211_bss_conf` represent mac80211 internal and driver-visible per-link state.
- `struct link_container` packages dynamically allocated link data and BSS config together.
- `ieee80211_link_init()`, `ieee80211_link_setup()`, and `ieee80211_link_stop()` initialize, type-setup, and stop an individual link.
- `ieee80211_vif_set_links()` changes the valid/dormant link set.
- `ieee80211_set_active_links()` and `ieee80211_set_active_links_async()` switch station active links.
- AP VLAN helpers are `ieee80211_apvlan_link_setup()`, `ieee80211_apvlan_link_clear()`, and internal `ieee80211_update_apvlan_links()`.

## Control Flow

Per-link initialization sets `link->sdata`, `link_id`, BSS config ownership, TX power defaults, channel-switch/color/DFS works, AP/AP VLAN addresses, debugfs entries for non-default links, and RCU pointers in both `sdata->link[]` and `vif.link_conf[]`.

Valid-link changes flow through `ieee80211_vif_update_links()`. It computes added and removed masks, allocates new `link_container` objects first, snapshots old pointers for rollback, removes old RCU pointers, initializes added links, optionally reinitializes deflink when returning to non-MLO, checks duplicate link addresses, tears down removed links and their keys, updates bitmaps, calls `drv_change_vif_links()`, updates AP VLANs, and frees retired link containers after the wrapper returns.

Active-link switching is station-only. `_ieee80211_set_active_links()` validates usable links, calls the driver before adding links, releases channels and TDLS peers for removed links, assigns channels for added links, updates all STAs through `drv_change_sta_links()`, switches per-link keys with `ieee80211_key_switch_links()`, notifies link info for newly active links, updates `vif.active_links`, and calls the driver again for removals. `ieee80211_set_active_links()` may perform a two-step transition when old and new active masks overlap.

AP VLAN propagation mirrors valid links and addresses from the AP BSS and narrows 4-address VLAN links to the associated station's valid links when applicable.

## Dependencies

The file depends on `ieee80211_i.h`, `driver-ops.h`, `key.h`, debugfs netdev helpers, station lists, channel context helpers, managed station link setup/stop, CSA/color/DFS work callbacks, and cfg80211 CAC events. It requires the wiphy mutex for most state changes.

## Integration Points

- Driver callbacks include `drv_change_vif_links()`, `drv_can_activate_links()`, and `drv_change_sta_links()`.
- Key management integrates through link-key removal/freeing and active-link key hardware switching.
- Interface code calls link init during `sdata` setup, AP VLAN setup during open, and link stop/clear during teardown.
- Station management provides per-link managed setup/stop, QoS updates, aggregate recalculation, TDLS teardown, and notification bits.
- Debugfs is added/removed for non-default links.

## Risks

- RCU pointer replacement and deferred freeing are central. Freeing link containers before readers drain would be unsafe.
- Link removal cannot fully roll back key teardown, so driver change failures after key removal are especially sensitive.
- Active-link switching intentionally keeps internal state consistent even when channel assignment warns; this can rely on external recovery.
- AP VLAN link masks must track AP and station link masks correctly to avoid stale addresses or invalid channel contexts.
- Duplicate per-link addresses are rejected late enough that rollback must restore old pointers and bitmaps.

## Test/Build Signals

- Build coverage should include MLO, AP, AP VLAN, and station modes.
- Runtime warnings cover invalid link masks, duplicate addresses, missing link data, unexpected interface types, driver change failures, and channel assignment failures.
- Functional tests should cover transition from deflink to MLO links and back, AP VLAN propagation, station active-link switch with overlapping and disjoint masks, link key removal, CAC abort on stop, and async active-link work.
