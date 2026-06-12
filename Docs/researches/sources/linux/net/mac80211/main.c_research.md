# Research: sources/linux/net/mac80211/main.c

## Purpose

`main.c` provides mac80211 core initialization, hardware allocation/registration/unregistration/freeing, global hardware configuration, filter configuration, BSS/link change notification dispatch, queued RX/TX-status handling, hardware restart work, IP address notifiers, default management frame subtype policy, cipher-suite setup, and module init/exit.

## Important APIs/Data Structures

- `ieee80211_alloc_hw_nm()`, `ieee80211_register_hw()`, `ieee80211_unregister_hw()`, and `ieee80211_free_hw()` are the core public hardware lifecycle APIs.
- `struct ieee80211_local` is allocated as wiphy private data and initialized with workqueues, tasklets, lists, locks, channel context state, scan/ROC state, TXQ/AQL defaults, LED names, and hardware defaults.
- `ieee80211_configure_filter()` computes driver filter flags and multicast hash.
- `ieee80211_hw_config()`, `ieee80211_hw_conf_chan()`, and emulated chanctx callbacks manage `hw.conf`.
- `ieee80211_bss_info_change_notify()`, `ieee80211_vif_cfg_change_notify()`, and `ieee80211_link_info_change_notify()` dispatch configuration changes to modern or legacy driver callbacks.
- `ieee80211_restart_hw()` queues `ieee80211_restart_work()` for device recovery.

## Control Flow

Allocation validates required driver ops, channel-context callback consistency, and BSS/link callback combinations; allocates a wiphy with enough private memory for `ieee80211_local` and driver data; sets cfg80211 capabilities and mac80211 defaults; initializes lists, locks, work items, tasklets, queues, AQL, scan/ROC, LEDs, and radiotap defaults; then returns `hw`.

Registration validates queue/control, TDLS, NAN, WoWLAN, MLO, interface-combination, checksum, band, queue, and capability constraints. It derives default channels, supported scan IE lengths, cipher suites, AP VLAN/monitor support, mesh flags, signal type, feature flags, workqueue, TX headroom, WEP/rate-control/TXQ/LED state, registers the wiphy, creates debugfs, optionally adds a default station interface, and registers IPv4/IPv6 notifiers. Failure labels unwind initialized subsystems in reverse order.

Unregistration kills tasklets, unregisters notifiers, removes all interfaces, tears down TXQ flows, cancels wiphy work, cancels restart work, clears pending TX/SKB queues, unregisters the wiphy, destroys the workqueue, exits LEDs, and frees scan request storage. Final freeing destroys mutexes/IDRs, stops station info, frees LED names and copied bands, then frees the wiphy.

Hardware configuration paths compute channel, SMPS, offchannel, radar, and power changes for chanctx-emulating drivers, then invoke `drv_config()`. Filter configuration computes new FIF flags from multicast, scan, monitor, and registration state, calls `drv_prepare_multicast()` and `drv_configure_filter()`, then stores the accepted flags.

## Dependencies

This file depends on mac80211 public APIs, cfg80211/nl80211, net namespaces, IP address notifiers, drop reasons, rate control, WEP, mesh, LED, debugfs, driver ops, scanning, ROC, channel contexts, TXQ, station info, and kernel module init/exit infrastructure.

## Integration Points

- Driver callbacks are validated and invoked across hardware config, filter config, channel context emulation, BSS/link/vif changes, restart/reconfig, IPv6 address changes, and registration.
- Interface management integrates through `ieee80211_if_add()`, `ieee80211_remove_interfaces()`, and `ieee80211_iface_init()/exit()`.
- Key/cipher behavior is exposed through wiphy cipher suites and FIPS/SW crypto checks.
- cfg80211 integration is through wiphy creation/registration/unregistration, capabilities, flags, interface combinations, scan/remain-on-channel limits, and shutdown on restart failure.
- RX/TX-status processing dispatches queued SKBs to `ieee80211_rx()` and `ieee80211_tx_status_skb()`.

## Risks

- Registration has many capability invariants. Drivers that advertise inconsistent MLO, chanctx, queue, cipher, TDLS, NAN, or WoWLAN support are rejected or warned.
- Failure unwinding must match initialization order to avoid leaks, registered notifiers after partial failure, or live LEDs/workqueues.
- `ieee80211_bss_info_change_notify()` supports both split modern callbacks and legacy `bss_info_changed`; incorrect changed-bit classification can notify the wrong callback.
- Restart work holds RTNL and wiphy locks, flushes work, cancels scans/ROC, synchronizes packet processing, and reconfigures hardware. Ordering mistakes risk deadlocks or callbacks during reconfig.
- Filter configuration uses driver-mutated `new_flags`; the sentinel bit detects drivers that fail to clear unsupported flags.

## Test/Build Signals

- Build configurations should cover IPv4/IPv6 notifiers, mesh enabled/disabled, FIPS, MLO-capable drivers, chanctx emulation, LEDs, debugfs, and rate control.
- Runtime signals include warnings for invalid driver ops, unsupported feature combinations, bad chandefs, unsupported queues, pending SKBs on unregister, and restart failure shutdown.
- Functional tests should exercise hardware allocation/register/unregister/free, default interface creation, filter reconfiguration, channel-context emulation, BSS/link notifications, restart recovery, IP notifier ARP/IPv6 updates, and registration failure unwinds.
