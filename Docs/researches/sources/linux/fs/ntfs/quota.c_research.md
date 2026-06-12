# Research: sources/linux/fs/ntfs/quota.c

## Purpose
`quota.c` marks NTFS quota metadata out of date so Windows can rescan and rebuild quota accounting. It does not implement full quota enforcement; it updates the defaults entry in `$Quota/$Q`.

## Important APIs/Data Structures
- `ntfs_mark_quotas_out_of_date(struct ntfs_volume *vol)` is the sole exported function.
- It uses `struct ntfs_index_context` to access the `$Q` index and `struct quota_control_entry` to inspect and update quota flags.
- Important constants are `QUOTA_DEFAULTS_ID`, `QUOTA_VERSION`, `QUOTA_FLAG_OUT_OF_DATE`, `QUOTA_FLAG_TRACKING_ENABLED`, `QUOTA_FLAG_TRACKING_REQUESTED`, and `QUOTA_FLAG_PENDING_DELETES`.

## Control Flow
The function returns success immediately if the volume is already marked quota-out-of-date. Otherwise it verifies quota inodes are open, locks `vol->quota_q_ino`, opens the `I30` index context, looks up the defaults quota ID, validates minimum entry size and supported quota version, and checks whether quota state requires an out-of-date mark. If tracking is active/requested or pending deletes exist, it sets the out-of-date flag and marks the index entry dirty. It then closes the context, unlocks the inode, sets the in-memory volume flag, and returns true. Error paths release the context when present, unlock, and return false.

## Dependencies
The file includes `index.h`, `quota.h`, `debug.h`, and `ntfs.h`. It depends on volume flags, index lookup/context APIs, inode locking, endian helpers, and NTFS logging.

## Integration Points
Mount/remount or metadata-modifying code can call `ntfs_mark_quotas_out_of_date()` when Linux-side writes may make NTFS quota accounting unreliable. The durable signal is the modified defaults entry in the `$Quota` index; the in-memory signal is `NVolSetQuotaOutOfDate(vol)`.

## Risks
The function requires both quota inodes to be open. If the defaults entry is missing, malformed, or has an unsupported version, it fails and logs an error, leaving quota state unchanged. It deliberately avoids marking out-of-date when quota tracking is not enabled/requested and there are no pending deletes.

## Test/Build Signals
Build signals are quota structure and index API compatibility. Runtime signals include successful dirtying of the defaults entry on volumes with enabled quota tracking, no-op success when already marked, no-op success when tracking is inactive, and false returns for missing quota inodes or malformed defaults entries.
