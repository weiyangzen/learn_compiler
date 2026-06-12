# Research: sources/linux/net/mac80211/debugfs_key.h

## Purpose
`debugfs_key.h` provides the small key-debugfs interface used by mac80211 key management code. It hides debugfs availability behind Kconfig stubs.

## Important APIs/Data Structures
When debugfs is enabled, the header declares add/remove/update functions for `struct ieee80211_key` and default-key symlink management for `struct ieee80211_sub_if_data`. When disabled, it defines inline no-op versions with identical signatures.

## Control Flow
The only control flow is Kconfig selection. Key paths can call the functions unconditionally and get either real debugfs side effects or no-ops.

## Dependencies
The header references `struct ieee80211_key` and `struct ieee80211_sub_if_data` through declarations available from including contexts. It depends on `CONFIG_MAC80211_DEBUGFS`.

## Integration Points
Key installation, deletion, and default-key selection code include this header to update debugfs state without depending directly on `debugfs_key.c`.

## Risks
Missing stubs for any new key-debugfs entry point would break disabled-debugfs builds. Since no real locking is enforced in the header, callers must respect locking requirements documented by the implementation, notably the wiphy lock around default-key symlink updates.

## Test/Build Signals
Both debugfs-enabled and disabled builds should compile. Disabled builds should preserve key behavior with all functions optimized away.
