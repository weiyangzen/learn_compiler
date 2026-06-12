# Research: sources/linux/net/wireless/mesh.c

## Purpose
Provides cfg80211 mesh defaults and helpers for joining, leaving, and presetting mesh channels.

## Important APIs/Data Structures
Exports `default_mesh_config` and `default_mesh_setup`, populated from local constants for HWMP, peer-link, TTL, beacon, DTIM, awake window, and timeout defaults. Main functions are `__cfg80211_join_mesh()`, `cfg80211_set_mesh_channel()`, and `cfg80211_leave_mesh()`. Runtime state is in `wdev->u.mesh`.

## Control Flow
Join verifies mesh iftype, secure mesh capability, no existing mesh ID, nonempty mesh ID, driver `join_mesh`, and no active CAC. It uses an explicit chandef, a preset chandef, or the first usable non-NO_IR/non-disabled/non-radar channel. It fills default basic rates when absent, checks DFS requirements and userspace DFS handling, verifies beacon permission, calls `rdev_join_mesh()`, and records mesh ID/chandef/beacon interval on success. Channel setting either handles the libertas compatibility path or stores a preset chandef before joining. Leave calls `rdev_leave_mesh()` and clears mesh state on success.

## Dependencies
Depends on nl80211/cfg80211 public mesh structures, `core.h`, `rdev-ops.h`, channel DFS/beacon helpers, and driver mesh operations.

## Integration Points
Called by nl80211 mesh commands and by `core.c` when netdevices come up in mesh mode with legacy preset mesh IDs. DFS updates after leave integrate with MLME/regulatory channel maintenance.

## Risks
The libertas compatibility path intentionally bypasses normal 802.11 mesh join semantics. Auto-channel selection avoids radar and NO_IR channels but may not match userspace expectations. DFS-required channels are rejected unless userspace handles DFS. State is only cleared after successful driver leave.

## Test/Build Signals
Builds into `cfg80211.o`. Tests should cover explicit/preset/auto channel join, secure mesh without capability, active CAC rejection, basic rate defaults, DFS-required handling, regulatory beacon denial, libertas channel setting, and leave state cleanup.
