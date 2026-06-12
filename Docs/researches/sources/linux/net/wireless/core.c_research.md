# Research: sources/linux/net/wireless/core.c

## Purpose
Implements cfg80211 core registration, lifecycle, work serialization, netdevice notifier handling, rfkill integration, namespace switching, interface teardown, and module initialization/exit.

## Important APIs/Data Structures
Key exported APIs include `wiphy_new_nm()`, `wiphy_register()`, `wiphy_unregister()`, `wiphy_free()`, `cfg80211_register_netdevice()`, `cfg80211_unregister_wdev()`, `cfg80211_shutdown_all_interfaces()`, `cfg80211_stop_link()`, `wiphy_work_queue()`, delayed/hrtimer work helpers, and wiphy index lookup helpers. Central state is `struct cfg80211_registered_device`, global `cfg80211_rdev_list`, `cfg80211_wq`, and per-wiphy `wiphy_work_list`.

## Control Flow
Allocation creates an `rdev`, validates operation-pair expectations, initializes locks/lists/work items/rfkill/default MIB values, and names the wiphy. Registration validates capabilities, bands, interface combinations, regulatory flags, vendor commands, PMSR, WoWLAN, and multi-radio state; it adds the device, list entry, debugfs entries, nl80211 notification, regulatory registration, and rfkill registration. Unregister waits for open interfaces, removes userspace visibility, unregisters regulatory state, drains work, and frees auxiliary config. Netdevice notifier callbacks initialize/register/unregister wireless devices, handle up/down counts, leave active modes, cancel scans, and enforce rfkill/iftype constraints.

## Dependencies
Depends on nl80211, sysfs, debugfs, WEXT compatibility, regulatory, rfkill, RTNL, netdevice notifier, pernet operations, and driver operation wrappers from `rdev-ops.h`. Locking relies on RTNL plus `wiphy->mtx`, with some RCU-protected list traversal.

## Integration Points
This is the hub for all researched wireless files: AP/IBSS/mesh/MLME/channel helpers are called from leave, notifier, registration, and workqueue paths. Module init brings up pernet, sysfs, netdevice notifier, nl80211, debugfs, regulatory, and cfg80211 workqueue services.

## Risks
Lifecycle ordering is critical: userspace visibility must be removed before freeing state, and pending work must be drained under correct locks. Capability validation is broad and easy to regress with new driver features. Namespace rollback and netdevice notifier paths can partially mutate state before errors. Workqueue processing has a runaway limit to guard requeue loops.

## Test/Build Signals
Builds as the core of `cfg80211.o`. Validation signals include wiphy registration failure injection, module load/unload, rfkill blocking, netdevice up/down/unregister, namespace moves, WEXT and debugfs configurations, multi-radio registration, and lockdep/RCU checks.
