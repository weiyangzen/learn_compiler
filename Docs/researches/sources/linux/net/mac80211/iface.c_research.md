# Research: sources/linux/net/mac80211/iface.c

## Purpose

`iface.c` implements mac80211 virtual interface lifecycle and netdev glue. It owns interface list rules, MAC address changes, open/stop transitions, monitor virtual-interface handling, per-interface work dispatch, type changes, interface allocation/removal, multicast/filter bookkeeping, CSA queue blocking, and default per-interface setup.

## Important APIs/Data Structures

- `struct ieee80211_sub_if_data` is the central per-interface object. The file initializes type-specific `sdata->u.*` unions, queues, work items, BSS/link pointers, netdev ops, offload flags, and per-link default state.
- `struct ieee80211_local` holds the protected `interfaces` list, `mon_list`, `monitor_sdata`, `open_count`, filter counters, queue state, and hardware configuration state.
- `ieee80211_do_open()`, `ieee80211_do_stop()`, `ieee80211_if_add()`, `ieee80211_if_remove()`, `ieee80211_if_change_type()`, `ieee80211_remove_interfaces()`, and `ieee80211_sdata_stop()` are the major lifecycle entry points.
- Netdev operation tables are selected by interface purpose: `ieee80211_dataif_ops`, `ieee80211_monitorif_ops`, and `ieee80211_dataif_8023_ops`.
- Work handlers include `ieee80211_iface_work()` for queued management/status processing and `ieee80211_activate_links_work()` for async active-link changes.
- Helper APIs manage state transitions: `ieee80211_recalc_txpower()`, `ieee80211_recalc_idle()`, `ieee80211_adjust_monitor_flags()`, `ieee80211_recalc_offload()`, and `ieee80211_set_default_queues()`.

## Control Flow

Interface open begins in `ieee80211_open()`, which validates the address, checks concurrency constraints, and calls `ieee80211_do_open()`. `ieee80211_do_open()` starts hardware on the first open, handles type-specific setup such as AP VLAN inheritance and monitor virtual-interface creation, adds real driver interfaces where needed, configures filters/offload/queues, initializes WMM defaults, updates hardware config, recalculates power-save state, and marks the `sdata` running.

Stop begins in `ieee80211_stop()` or `ieee80211_sdata_stop()` and funnels into `ieee80211_do_stop()`. The stop path clears running state, cancels scans/ROC, runs type-specific shutdown for station/IBSS/AP VLAN/monitor, flushes stations before removing driver interfaces, updates filter counters, cancels works/timers, frees keys and pending SKBs, purges TXQs, handles CAC aborts, removes driver interfaces, recalculates PS/idle/offload state, and stops the device when the final interface closes.

Creation uses `ieee80211_if_add()`: allocate either a netdev-backed interface or wireless-dev-only P2P/NAN object, assign an address with `ieee80211_assign_perm_addr()`, initialize type-independent data through `ieee80211_sdata_init()`, configure type-specific data with `ieee80211_setup_sdata()`, register the netdev when present, then link into `local->interfaces` under `iflist_mtx`. Removal unlinks from the list, purges TXQs, waits for RCU, unregisters the wireless device, and tears down non-netdev interfaces directly.

Queued management work is centralized in `ieee80211_iface_work()`. It drains `sdata->skb_queue` and `status_queue`, routes action frames to BA, HT, VHT, S1G, EHT, station, IBSS, mesh, or OCB handlers, then invokes type-specific background work.

## Dependencies

This file depends heavily on `ieee80211_i.h`, station management (`sta_info.h`), mesh, LED, rate, WME, debugfs, and `driver-ops.h`. External kernel dependencies include netdevice, rtnetlink, RCU, cfg80211/nl80211, SKB queues, timers/work, and ARP/ethernet helpers. Many operations require RTNL plus the wiphy mutex, with interface list mutation additionally protected by `iflist_mtx` and exposed through RCU.

## Integration Points

- Driver integration occurs through `drv_start()`, `drv_stop()`, `drv_add_interface()`, `drv_remove_interface()`, `drv_change_interface()`, `drv_update_vif_offload()`, `drv_config_iface_filter()`, `drv_net_setup_tc()`, and forwarding/offload callbacks.
- cfg80211 integration appears through wireless-device registration/unregistration, `cfg80211_shutdown_all_interfaces()`, `cfg80211_stop_iface()`, CAC events, interface type parameters, and netdev notifier handling.
- Link management calls into `ieee80211_link_init()`, `ieee80211_link_setup()`, `ieee80211_link_release_channel()`, AP VLAN link helpers, and async active-link switching.
- Key, mesh, station, IBSS, OCB, scanning, ROC, TXQ, debugfs, LED, power-save, and hardware-config modules are all driven from interface state changes.

## Risks

- Locking order is critical. Interface list writes require RTNL, wiphy mutex, and `iflist_mtx`; readers may rely on any of those or RCU.
- Stop ordering is delicate: stations are flushed before driver interface removal to avoid callbacks with invalid VIF state, while SKB reclamation is split to avoid freeing TX SKBs with interrupts disabled.
- Monitor handling has two modes, active monitor and virtual monitor; incorrect counter or flag updates can break filter configuration, offload eligibility, or idle state.
- Runtime type change is intentionally constrained and warns that `ieee80211_do_open()` must not fail after prechecks; driver state can otherwise diverge from mac80211 state.
- AP VLAN and MBSSID cleanup touch parent/child state and buffered frames; ordering mistakes can leave stale BSS or link references.

## Test/Build Signals

- Compile coverage should include `CONFIG_MAC80211`, monitor, AP VLAN, NAN, mesh, MLO, and TX encapsulation offload paths because this file contains many conditional paths.
- Runtime signals include `WARN_ON()` checks for invalid queues, unexpected interface types, invalid MLD teardown, remaining open counts, and CSA/link state.
- Functional validation should exercise interface add/remove, open/close, MAC address change while powered, monitor creation/removal, AP VLAN close, type change, mesh/station queued management work, and all-interface unregister.
