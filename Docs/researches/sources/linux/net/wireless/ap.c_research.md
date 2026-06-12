# Research: sources/linux/net/wireless/ap.c

## Purpose
Provides cfg80211 AP/P2P-GO stop logic, including per-link teardown for multi-link AP operation and cleanup of cfg80211 state after the driver stops beaconing.

## Important APIs/Data Structures
The main exported internal function is `cfg80211_stop_ap()`. The helper `___cfg80211_stop_ap()` handles one link. It operates on `struct cfg80211_registered_device`, `struct net_device`, `struct wireless_dev`, and per-link AP state under `wdev->links[link_id].ap`.

## Control Flow
For a single link, the function verifies the driver has `stop_ap`, the interface is AP or P2P GO, and the link has a nonzero beacon interval. It calls `rdev_stop_ap()`. On success it clears connection owner, beacon interval, AP chandef, SSID length, QoS map, optionally sends `nl80211_send_ap_stopped()`, and schedules DFS channel update. It always schedules `cfg80211_disconnect_work` before returning. The public wrapper either stops one requested link or iterates all valid links, attempting every link even if an earlier one fails.

## Dependencies
Depends on `nl80211.h`, `core.h`, and `rdev-ops.h`. It expects the wiphy lock to be held, as asserted by `lockdep_assert_wiphy()`. It uses `for_each_valid_link()` for multi-link iteration.

## Integration Points
Called by cfg80211 leave paths in `core.c`, netdevice down handling, and AP control paths from nl80211. The DFS update integrates with `mlme.c` channel state work and regulatory propagation.

## Risks
State cleanup only runs after successful driver stop; driver failures leave AP state intact. In multi-link stop, the last nonzero error is returned while all links are attempted, so callers should not assume no partial teardown occurred. Scheduling disconnect work after every attempt may have broad side effects.

## Test/Build Signals
Built into `cfg80211.o`. Tests should cover AP and P2P GO, invalid iftypes, missing driver op, stopped links returning `-ENOENT`, multi-link partial failures, notification on/off behavior, and DFS updates after beaconing shutdown.
