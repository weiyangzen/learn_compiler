# Research: sources/linux/net/wireless/core.h

## Purpose
Defines cfg80211 private core structures, inline helpers, event types, and internal function prototypes shared across `net/wireless` implementation files.

## Important APIs/Data Structures
The dominant structure is `struct cfg80211_registered_device`, which embeds `struct wiphy` and owns cfg80211 ops, rfkill, BSS/scanning state, scheduled scans, work items, DFS/background radar state, management registration state, wiphy work serialization, and device lists. Other key structures are `struct cfg80211_scan_request_int`, `struct cfg80211_internal_bss`, `struct cfg80211_event`, `struct cfg80211_cached_keys`, `struct cfg80211_beacon_registration`, `struct cfg80211_cqm_config`, and `struct cfg80211_colocated_ap`.

## Control Flow
The header does not run code directly, but it establishes shared contracts: `wiphy_to_rdev()` maps public wiphy to private rdev; `for_each_rdev()` asserts RTNL for global list traversal; BSS hold/unhold helpers manage references for transmitted BSS relationships; prototypes route mode-specific operations through AP, IBSS, mesh, MLME, SME, scan, regulatory, and PMSR modules.

## Dependencies
Includes netdevice, rbtree, debugfs, rfkill, workqueue, RTNL, genetlink, public `net/cfg80211.h`, and regulatory internals. Many prototypes rely on nl80211 enums and cfg80211 public request/response structures.

## Integration Points
All researched wireless C files include this header directly or indirectly. It is the private API that connects `core.c` lifecycle code with `ap.c`, `ibss.c`, `mesh.c`, `mlme.c`, `chan.c`, `debugfs.c`, and `ethtool.c`.

## Risks
Because `struct wiphy` must remain last in `struct cfg80211_registered_device`, layout changes can break `wiphy_priv()` assumptions. Helpers such as `cfg80211_hold_bss()` must remain paired with unhold/put behavior in event paths. Adding fields or prototypes without corresponding initialization/cleanup in `core.c` can create lifecycle leaks.

## Test/Build Signals
Header changes are validated by building all cfg80211 objects and configurations such as WEXT, debugfs, PM, and KUnit. Layout-sensitive changes need runtime registration/unregistration tests and BSS reference leak checks.
