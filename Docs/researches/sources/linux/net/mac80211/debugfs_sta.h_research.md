# Research: sources/linux/net/mac80211/debugfs_sta.h

## Purpose
`debugfs_sta.h` declares station and link-station debugfs lifecycle helpers and hides them behind Kconfig stubs.

## Important APIs/Data Structures
Enabled builds declare add/remove functions for `struct sta_info` and `struct link_sta_info`, plus driver-specific link-station debugfs add/remove helpers. Disabled builds provide inline no-op functions.

## Control Flow
All behavior is selected by `CONFIG_MAC80211_DEBUGFS`. Callers can invoke the APIs from station lifecycle code without local Kconfig conditionals.

## Dependencies
The header includes `sta_info.h` for station and link-station types. It depends on `CONFIG_MAC80211_DEBUGFS`.

## Integration Points
Station insertion/removal, MLO station link activation, and driver callback wrappers use these APIs to keep debugfs aligned with station state.

## Risks
The header does not encode locking or object-state requirements; callers must follow the implementation's assumptions about station directories already existing and link-station debugfs directories being valid.

## Test/Build Signals
Both debugfs-enabled and disabled builds should compile. Enabled runtime tests should show station directories appearing and disappearing with station lifecycle events; disabled builds should have no debugfs side effects.
