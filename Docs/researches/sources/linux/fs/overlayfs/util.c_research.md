# Research: sources/linux/fs/overlayfs/util.c

## Purpose
`util.c` provides the shared overlayfs utility layer: write access wrappers, credential override, file-handle capability checks, stack allocation/freeing, path and inode accessors, dentry/inode flag management, copy-up transaction helpers, xattr feature helpers, UUID initialization, in-use locks, nlink/index maintenance, metacopy/redirect/fs-verity helpers, volatile sync status, and attribute copying.

## Important APIs/Data Structures
Important APIs include `ovl_override_creds()`, `ovl_can_decode_fh()`, `ovl_stack_*()`, `ovl_alloc_entry()`, `ovl_free_entry()`, `ovl_path_real()`, `ovl_path_realdata()`, `ovl_dentry_*()` accessors, `ovl_has_upperdata()`, `ovl_set_upperdata()`, `ovl_copy_up_start()`, `ovl_copy_up_end()`, `ovl_init_uuid_xattr()`, `ovl_check_setxattr()`, `ovl_inuse_trylock()`, `ovl_need_index()`, `ovl_nlink_start()`, `ovl_check_metacopy_xattr()`, `ovl_get_redirect_xattr()`, `ovl_validate_verity()`, `ovl_sync_status()`, and `ovl_copyattr()`.

## Control Flow
Most functions are small shared control points. Copy-up begins by locking the overlay inode and acquiring upper write access unless already copied up, then ends by releasing both. Path accessors choose upper, lower, lowerdata, or realdata based on `ovl_entry` state and upperdata flags. Xattr helpers check private overlay markers, initialize UUIDs, parse metacopy and redirect data, and degrade behavior when upper xattrs are unavailable. Nlink helpers synchronize link-changing operations with copy-up and clean index entries when nlink reaches zero.

## Dependencies
The file depends on VFS mount/write accounting, credential override, exportfs, xattrs, file attributes, uuid, fs-verity, namei, ratelimited logging, and overlayfs structures declared in `overlayfs.h`/`ovl_entry.h`. It calls into copy-up, inode, dir, and namei helpers for origin/index/nlink work.

## Integration Points
Almost every overlayfs implementation file uses these helpers. `namei.c` uses redirect, metacopy, lowerdata, verity, path, and index helpers. `readdir.c` uses directory cache/version and path helpers. `super.c` uses file-handle capability, in-use locks, UUID, sync, and xattr probing. `xattrs.c` and inode/file code use real path and copy-up helpers.

## Risks
Several helpers rely on memory barriers: lowerdata layer/dentry publication and upperdata visibility must stay ordered. In-use inode flags protect concurrent overlay mounts and must be balanced. Metacopy and redirect xattr parsing is security-sensitive. Nlink/index cleanup must not remove live indexed aliases. Volatile sync status must surface upper writeback errors correctly.

## Test/Build Signals
Tests should stress copy-up races, upperdata/metacopy transitions, lowerdata lazy publication, in-use mount conflicts, UUID persistence, xattr fallback, redirect validation, fs-verity digest mismatch, nlink changes on indexed hardlinks, volatile sync error propagation, and idmapped attribute copying.
