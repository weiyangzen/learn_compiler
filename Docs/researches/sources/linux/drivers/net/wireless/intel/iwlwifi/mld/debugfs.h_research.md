# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/debugfs.h

## Purpose
This header provides macro infrastructure for MLD debugfs file operations. It standardizes open/read/write wrappers, per-open buffers, wiphy locking, object-to-MLD lookup, and simple release behavior.

## Important APIs/data structures
Macros include `MLD_DEBUGFS_OPEN_WRAPPER`, `MLD_DEBUGFS_READ_WRAPPER`, `_MLD_DEBUGFS_READ_FILE_OPS`, `WIPHY_DEBUGFS_WRITE_FILE_OPS`, `WIPHY_DEBUGFS_READ_FILE_OPS_MLD`, `WIPHY_DEBUGFS_WRITE_FILE_OPS_MLD`, `WIPHY_DEBUGFS_READ_WRITE_FILE_OPS_MLD`, and `IEEE80211_WIPHY_DEBUGFS_READ_WRITE_FILE_OPS`. Helper functions map `ieee80211_link_sta`, `ieee80211_bss_conf`, and `ieee80211_vif` to `struct iwl_mld`.

## Control flow
Generated open functions reject RDWR access, allocate a small private buffer object, store the target argument, and attach it to `file->private_data`. Generated read paths call the backing read function once and serve the cached buffer with `simple_read_from_buffer()`. Generated write paths copy user data into bounded stack or per-open buffers and invoke `wiphy_locked_debugfs_write()` with the relevant MLD object.

## Dependencies
It depends on debugfs file operation types, allocation helpers, mac80211 object layouts, wiphy-locked debugfs helpers, and MLD vif/sta accessors from `iface.h` and `sta.h`.

## Integration points
`debugfs.c` uses these macros to declare file operations for top-level MLD files, vif files, and link-station files without repeating boilerplate.

## Risks
Macro-generated code can obscure argument types and buffer sizes. Read caching means dynamic values may not change during one open file read sequence. Some wrappers use stack buffers while MLD read/write wrappers use per-open buffers; backing functions must honor the supplied size.

## Test/build signals
Build signals include successful macro expansion for MLD, vif, bss_conf, and link_sta object types. Runtime signals include correct rejection of RDWR opens, no leaks on release, bounded user input, and wiphy lock coverage around debugfs operations.
