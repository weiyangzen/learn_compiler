# Research: sources/linux/net/mac80211/debugfs_netdev.c

## Purpose
`debugfs_netdev.c` builds interface-level and link-level debugfs trees for mac80211 virtual interfaces. It exposes rate-control masks, interface flags/state, queue stats, station/AP/IBSS/mesh diagnostics, MLO active link controls, TSF controls, SMPS controls, and driver-owned per-VIF/per-link debugfs hooks.

## Important APIs/Data Structures
Main exported functions are `ieee80211_debugfs_remove_netdev()`, `ieee80211_debugfs_rename_netdev()`, `ieee80211_debugfs_recreate_netdev()`, `ieee80211_link_debugfs_add()`, `ieee80211_link_debugfs_remove()`, `ieee80211_link_debugfs_drv_add()`, and `ieee80211_link_debugfs_drv_remove()`. Core data is `struct ieee80211_sub_if_data`, `struct ieee80211_link_data`, `struct ieee80211_if_managed`, AP/mesh private state, and `struct ieee80211_bss_conf`.

## Control Flow
Generic read/write wrappers route debugfs access through `wiphy_locked_debugfs_read()` and `_write()`, then call per-file format or parse helpers. `ieee80211_debugfs_add_netdev()` creates `netdev:<name>`, a `stations` subdir, interface files, and default-link files unless the VIF is MLD. MLO link add creates `link-<id>` and per-link files. Recreate removes the old tree, rebuilds standard files, then asks the driver to repopulate driver-specific debugfs when the interface is already in the driver.

## Dependencies
The file depends on Linux debugfs, netdevice and cfg80211 types, mac80211 rate and MLME helpers, `driver-ops.h` driver debugfs callbacks, and optional `CONFIG_MAC80211_MESH`. Several writes call functional mac80211 paths such as `ieee80211_set_active_links()`, `ieee80211_beacon_loss()`, `ieee80211_tx_skb()`, TSF driver operations, and SMPS request handling.

## Integration Points
Interface lifecycle code calls add/remove/recreate/rename functions. Driver wrappers call `drv_vif_add_debugfs()` and `drv_link_add_debugfs()` to let hardware drivers add files under existing directories. Station debugfs uses the `stations` subdirectory created here. MLO code relies on link directories to separate per-link state.

## Risks
Writable files can inject test frames, force beacon-loss handling, change U-APSD settings, change active links, and adjust TSF, so they must stay debugfs-only and wiphy-locked. The helper `ieee80211_if_write_link_handler()` appears to cast its private data as `struct ieee80211_if_write_sdata_data` even though `ieee80211_if_write_link()` passes `struct ieee80211_if_write_link_data`; that is a notable maintenance risk for link write files. Directory recreation removes driver files and depends on follow-up driver callbacks to restore them.

## Test/Build Signals
Build with `CONFIG_MAC80211_DEBUGFS`, plus `CONFIG_MAC80211_MESH` for mesh file coverage. Runtime signals include correct `netdev:<ifname>` creation/rename/removal, no stale driver files after recreate, working per-link directories on MLO-capable wiphys, valid active-link writes, and successful read/write locking through wiphy debugfs helpers.
