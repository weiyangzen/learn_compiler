# Research: sources/linux/fs/smb/client/namespace.c

## Purpose
This file implements CIFS namespace automount support for traversing SMB DFS referrals and reparse/junction mount points. It builds derived device names, prepares submount filesystem contexts, and manages expiration of automounted CIFS mounts.

## Important APIs and Data Structures
- `cifs_automount_list`, `cifs_automount_task`, and `cifs_mountpoint_expiry_timeout` track automount expiry.
- `cifs_release_automount_timer()` shuts down the delayed expiry worker.
- `cifs_build_devname()` constructs a normalized `//server/share/prepath`-style device name from a UNC target plus optional prepath.
- `automount_fullpath()` builds the path used for automount, including `origin_fullpath` for DFS-derived mounts.
- `cifs_do_automount()` creates and mounts a submount filesystem context.
- `cifs_d_automount()` is the dentry automount entry point.
- `cifs_namespace_inode_operations` is the inode operation table used for automount-marked directory inodes.

## Control Flow
Automount expiry is driven by delayed work: `cifs_expire_automounts()` calls `mark_mounts_for_expiry()` and reschedules while the list is non-empty. A new automount calls `cifs_do_automount()`, rejects root dentries as stale, syncs root-session passwords into the mountpoint superblock context, creates a submount `fs_context`, duplicates the current SMB3 context, parses the full automount device path, rebuilds `ctx->source`, marks DFS automount/connection state when appropriate, and calls `fc_mount()`. The resulting mount is added to the expiry list by `cifs_d_automount()`.

## Dependencies
The file depends on Linux dcache, vfsmount, fs_context, path, and mount expiry APIs. CIFS-specific dependencies include `smb3_fs_context`, context duplication/parsing helpers, password synchronization, DFS origin tracking, path construction helpers, tcon locking, and mount context ownership fields.

## Integration Points
`inode.c` marks junction/reparse directory inodes with `S_AUTOMOUNT` and selects `cifs_namespace_inode_operations`. VFS automount traversal then calls `cifs_d_automount()`. DFS failover and referral logic rely on `origin_fullpath` and parsed SMB3 contexts to preserve the correct UNC/prepath lineage across nested mounts.

## Risks
- `origin_fullpath` is read under `tc_lock`; path prefix insertion must preserve buffer bounds or return `-ENAMETOOLONG`.
- Password synchronization before submount avoids unnecessary retry/password swaps; failures abort automount.
- Context duplication clears pointer fields before duplicating; missing a pointer could double-free or leak context state.
- Automount expiry must not race with active mounts, and release warns if the automount list is not empty.

## Test and Build Signals
- Runtime tests should traverse DFS links, nested DFS paths, root mountpoints, non-DFS reparse mountpoints, and automount expiration.
- Build signals include VFS automount support, SMB3 fs_context parsing, DFS automount flags, and password synchronization helpers.
