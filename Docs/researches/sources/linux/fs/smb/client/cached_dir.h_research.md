# Research: sources/linux/fs/smb/client/cached_dir.h

## Purpose
This header declares the CIFS cached directory handle and cached directory-entry data structures plus the public API used by SMB client directory, lease, reconnect, and debug code.

## Important APIs/Data Structures
- `struct cached_dirent` stores one cached directory entry name, position, and `cifs_fattr`.
- `struct cached_dirents` tracks a per-open-file dirent cache, validity/failure bits, expected position, list, mutex, and memory accounting.
- `struct cached_fid` represents a leased cached directory handle, including path, SMB FID, tcon, dentry, kref, work items, dirent cache, and `smb2_file_all_info`.
- `struct cached_fids` owns active and dying cached FID lists, a spinlock, delayed laundromat work, entry count, and aggregate dirent counters.
- Public functions initialize/free caches, open by path or dentry, close/drop handles, invalidate all handles, and process lease breaks.

## Control Flow
Consumers call `init_cached_dirs` to allocate a per-tcon cache, `open_cached_dir` or `open_cached_dir_by_dentry` to acquire referenced cached FIDs, and `close_cached_dir` to drop references. Invalidation paths call `drop_cached_dir_by_name`, `close_all_cached_dirs`, `invalidate_all_cached_dirs`, or `cached_dir_lease_break` depending on whether the trigger is removal, unmount, reconnect, or server lease break.

## Dependencies
The declarations depend on CIFS structures such as `cifs_fattr`, `cifs_fid`, `cifs_tcon`, `cifs_sb_info`, and SMB2 file-all-info, plus kernel list, mutex, atomic, kref, dentry, and workqueue primitives.

## Integration Points
The header is included by cached directory implementation code and debug/proc code. Directory enumeration and path operations outside this work item use the cache to reduce repeated directory opens when leases are available.

## Risks
The API exposes reference-counted handles, so callers must follow acquire/release rules. Validity is not just list membership; `is_valid_cached_dir` requires both a timestamp and active lease. The flexible-array-containing `file_all_info` must remain the final field of `struct cached_fid`.

## Test/Build Signals
Build signals include successful inclusion from cached-dir users with `CONFIG_CIFS`. Runtime signals include correct refcounting, valid/invalid lease gates, dirent memory accounting, and safe no-op behavior when a tcon has no cached-fids object.
