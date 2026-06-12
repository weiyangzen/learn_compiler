# Research: sources/linux/net/mac80211/debugfs_key.c

## Purpose
`debugfs_key.c` exposes per-key mac80211 debugfs files. It reports key metadata, cipher suite, TX/RX packet numbers, replay/error counters, raw key bytes, interface name, and symlinks from default-key slots and stations to key directories.

## Important APIs/Data Structures
The main APIs are `ieee80211_debugfs_key_add()`, `ieee80211_debugfs_key_remove()`, `ieee80211_debugfs_key_update_default()`, `ieee80211_debugfs_key_remove_mgmt_default()`, and `ieee80211_debugfs_key_remove_beacon_default()`. Data comes from `struct ieee80211_key`, its `conf` member, cipher-specific unions (`u.tkip`, `u.ccmp`, `u.aes_cmac`, `u.aes_gmac`, `u.gcmp`), and `sdata->debugfs`.

## Control Flow
Key creation assigns a monotonically increasing debugfs count, creates a directory under the PHY `keys` directory, optionally creates a station symlink, and registers files. Reads switch on cipher type to display the relevant replay counters and sequence state. `tx_spec` writes parse a 48-bit PN for supported AES/GCMP/CMAC ciphers and reject WEP, TKIP, oversized values, and malformed input. Default-key update removes old symlinks and recreates them to point at the selected key directory under the wiphy lock.

## Dependencies
The file depends on `debugfs.h` for formatted reads, `key.h` for key internals, Linux debugfs and allocation helpers, WLAN cipher constants, and wiphy RCU dereference helpers.

## Integration Points
It relies on `debugfs_hw_add()` having created `local->debugfs.keys`. Key install/remove/update paths call these functions to keep debugfs in sync. Station directories from `debugfs_sta.c` are linked by the optional `station` symlink.

## Risks
Raw key material is exposed through debugfs, so this code must remain gated by debugfs permissions and debugfs availability. The static `keycount` is global to the module and monotonically increases; it provides simple directory uniqueness but not per-PHY numbering. Sequence writes directly mutate `key->conf.tx_pn`, so it is a powerful diagnostic knob and should not be mistaken for normal configuration API.

## Test/Build Signals
Build with `CONFIG_MAC80211_DEBUGFS`. Runtime coverage should create keys for WEP, TKIP, CCMP/GCMP, and management ciphers, read cipher-specific files, verify invalid `tx_spec` writes fail, and confirm default key symlinks are removed/recreated under the relevant interface debugfs directory.
