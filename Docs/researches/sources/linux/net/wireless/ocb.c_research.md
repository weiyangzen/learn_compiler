# Research: sources/linux/net/wireless/ocb.c

## Purpose

This file implements cfg80211 support for OCB mode join and leave operations. OCB, used by 802.11 outside-the-context-of-a-BSS operation, is represented here as a thin cfg80211 state-management layer around driver callbacks.

## Important APIs/Data Structures

- `cfg80211_join_ocb(struct cfg80211_registered_device *rdev, struct net_device *dev, struct ocb_setup *setup)` validates an OCB join request, invokes the driver, and stores the active channel definition on success.
- `cfg80211_leave_ocb(struct cfg80211_registered_device *rdev, struct net_device *dev)` validates an OCB leave request, invokes the driver, and clears stored OCB channel state on success.
- `struct wireless_dev` is reached through `dev->ieee80211_ptr`; its `u.ocb.chandef` field records whether and where the interface is joined.
- `struct ocb_setup` carries the requested `cfg80211_chan_def`.

## Control Flow

`cfg80211_join_ocb()` asserts that the wiphy lock is held, rejects non-OCB interfaces, rejects devices without `join_ocb`, and rejects a missing channel. It then calls `rdev_join_ocb()`. Only after the driver returns success does cfg80211 persist `setup->chandef` in `wdev->u.ocb.chandef`.

`cfg80211_leave_ocb()` follows the inverse path. It asserts locking, rejects non-OCB interfaces, rejects devices without `leave_ocb`, and returns `-ENOTCONN` when no OCB channel is stored. On successful `rdev_leave_ocb()`, it zeroes the stored channel definition.

## Dependencies

- Includes `<linux/ieee80211.h>` and `<net/cfg80211.h>` for wireless types and constants.
- Includes `"nl80211.h"` for nl80211 interface types such as `NL80211_IFTYPE_OCB`.
- Includes `"core.h"` for registered-device internals and lock assertions.
- Includes `"rdev-ops.h"` for traced driver-operation wrappers `rdev_join_ocb()` and `rdev_leave_ocb()`.

## Integration Points

- Called by higher cfg80211/nl80211 paths after userspace requests an OCB join or leave.
- Delegates actual hardware/firmware work to the driver through `struct cfg80211_ops`.
- The stored `wdev->u.ocb.chandef` is later used by regulatory enforcement to validate active OCB channels and force leave if the channel becomes invalid.

## Risks

- Correctness depends on callers holding the wiphy lock; the file asserts but does not acquire it.
- State is updated only after successful driver calls, so a driver that partially joins/leaves but returns an error can leave cfg80211 and hardware state inconsistent.
- `WARN_ON(!setup->chandef.chan)` catches invalid setup but still returns `-EINVAL`; callers must not pass partially initialized channel definitions.
- Leave behavior depends on `wdev->u.ocb.chandef.chan` as the connection marker.

## Test/Build Signals

- Build coverage should verify that `join_ocb` and `leave_ocb` wrapper signatures match cfg80211 ops.
- Functional tests should attempt join/leave on OCB and non-OCB interface types, unsupported drivers, missing channel definitions, duplicate leaves, and successful state transitions.
- Regulatory tests that invalidate an OCB channel should observe `cfg80211_leave()` using the stored OCB channel definition.
