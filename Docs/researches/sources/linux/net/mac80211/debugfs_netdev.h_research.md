# Research: sources/linux/net/mac80211/debugfs_netdev.h

## Purpose
`debugfs_netdev.h` declares interface and link debugfs lifecycle helpers while allowing the rest of mac80211 to call them unconditionally.

## Important APIs/Data Structures
Enabled builds expose functions for removing, renaming, and recreating netdev debugfs trees, plus adding/removing standard and driver-specific link debugfs directories for `struct ieee80211_link_data`. Disabled builds provide inline no-op stubs.

## Control Flow
The header has only Kconfig-controlled dispatch. In debugfs builds the real functions maintain directory trees; otherwise all calls compile away.

## Dependencies
The header includes `ieee80211_i.h` for `struct ieee80211_sub_if_data` and `struct ieee80211_link_data`. It depends on `CONFIG_MAC80211_DEBUGFS`.

## Integration Points
Interface creation/removal/rename, MLO link activation, and driver add/remove wrappers call this API to keep debugfs synchronized with runtime object state.

## Risks
Lifecycle calls can occur while interfaces are being reconfigured or moved into/out of the driver. The header stubs make disabled-debugfs builds safe, but enabled-build callers must still handle object validity and the implementation's WARN conditions.

## Test/Build Signals
Compile both enabled and disabled debugfs builds. Runtime signals in enabled builds are clean directory removal/recreation during interface type changes, link activation changes, and driver reconfiguration without dangling debugfs dentries.
