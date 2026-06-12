# Research: sources/linux/fs/ubifs/dir.c

## Purpose

`dir.c` implements UBIFS VFS directory and namespace operations: lookup, create, tmpfile, readdir, link, unlink, mkdir, rmdir, mknod, symlink, rename, getattr, directory open/seek/release, and inode creation. Its central design constraint is UBIFS recovery: operations budget space before journal updates, write changed inodes immediately where possible, and maintain directory size/link metadata consistently with journaled dent nodes.

## Important APIs/Data Structures

- Inode creation:
  - `ubifs_new_inode()`.
  - Internal `inherit_flags()`.
- Directory/name operations:
  - `ubifs_lookup()`, `ubifs_create()`, `ubifs_tmpfile()`, `ubifs_readdir()`, `ubifs_link()`, `ubifs_unlink()`, `ubifs_check_dir_empty()`, `ubifs_rmdir()`, `ubifs_mkdir()`, `ubifs_mknod()`, `ubifs_symlink()`, `ubifs_rename()`, `ubifs_getattr()`.
- Rename helpers:
  - `do_rename()`, `ubifs_xrename()`, `create_whiteout()`, `lock_4_inodes()`, `unlock_4_inodes()`.
- Directory state:
  - `struct ubifs_dir_data` stores a saved dent node and seek cookie for stable consecutive `readdir()` calls.
- Published operation tables:
  - `ubifs_dir_inode_operations`.
  - `ubifs_dir_operations`.
- Repeated structures:
  - `struct fscrypt_name` for disk/user filename handling.
  - `struct ubifs_budget_req` for operation-specific budgeting.
  - `struct ubifs_dent_node` for TNC directory entries.

## Control Flow

`ubifs_new_inode()` allocates a VFS inode, initializes owner/timestamps/operation tables, prepares fscrypt state for normal inodes, inherits selected UBIFS flags, allocates a new inode number and creation sequence number, and adds non-xattr new inodes to the orphan list with `nlink == 0`. Callers later set the real link count and journal the inode/dentry atomically enough for recovery.

`ubifs_lookup()` prepares encrypted filename state, builds a dent key by name or no-key hash, looks up the dent in TNC, validates debug name matching, loads the target inode with `ubifs_iget()`, and enforces encryption-context consistency for encrypted directories.

Creation-like operations budget space, prepare names with fscrypt, allocate and initialize inodes, adjust parent size/link counts under `ui_mutex`, then call `ubifs_jnl_update()`. On failure they unwind directory size, link counts, names, and budgets. `ubifs_mknod()` stores encoded device data in inode private data; `ubifs_symlink()` stores encrypted or plain symlink contents in `ui->data`.

`ubifs_readdir()` maps UBIFS dent key hashes to VFS directory positions. It emits `.` and `..`, keeps the last full dent in `file->private_data`, converts encrypted disk names to user names when needed, and advances with `ubifs_tnc_next_ent()`. Position `2` is used as an end-of-directory sentinel.

Delete operations (`ubifs_unlink()` and `ubifs_rmdir()`) try to budget but continue on `-ENOSPC` because UBIFS reserves space for deletions. They purge xattrs, update link counts and directory size, journal the removal, and clear no-space flags if they had to proceed unbudgeted.

Rename flows first run fscrypt permission/setup checks. `ubifs_xrename()` handles `RENAME_EXCHANGE` by swapping two dentries and adjusting parent link counts for directory/non-directory exchanges. `do_rename()` handles normal rename, overwrite, and `RENAME_WHITEOUT`, budgeting the old/new dent changes, dirty old inode, optional whiteout inode, link-count changes, parent size changes, and final `ubifs_jnl_rename()`.

`ubifs_getattr()` fills standard stat data, exposes UBIFS inode flags as `STATX_ATTR_*`, reports `UBIFS_BLOCK_SIZE` as block size, and reports blocks only for regular files.

## Dependencies

- VFS APIs: inode/dentry operations, link counts, `d_splice_alias()`, `d_instantiate()`, `d_tmpfile()`, `generic_llseek_cookie()`, stat filling, and inode locks.
- fscrypt filename and inode APIs: lookup/create/link/rename/symlink setup, encrypted filename conversion, encryption-context permission checks.
- UBIFS TNC and key helpers: dent key initialization, next-entry iteration, TNC lookup by name/hash.
- UBIFS journal APIs: `ubifs_jnl_update()`, `ubifs_jnl_rename()`, `ubifs_jnl_xrename()`.
- UBIFS budgeting, orphan, xattr, security, ioctl, fsync, and fileattr helpers declared outside this file.
- Debug helpers from `debug.h`, especially `dbg_gen()`, `dbg_check_synced_i_size()`, and `ubifs_assert()`.

## Integration Points

- `ubifs_new_inode()` assigns operation tables defined in `dir.c` and `file.c`, making this file a bridge between VFS inode creation and UBIFS file/directory implementations.
- `crypto.c` calls `ubifs_check_dir_empty()` through fscrypt operations.
- `file.c` provides `ubifs_setattr()`, `ubifs_update_time()`, and `ubifs_fsync()` used in directory operation tables.
- The journal subsystem is the persistence boundary for all namespace mutations.
- Directory entries are indexed through the TNC, so readdir, lookup, rename, and emptiness checks all integrate with key/hash ordering.

## Risks

- Directory offsets are hash-based and do not provide full `seekdir()`/`telldir()` semantics; the comments explicitly note this prevents NFS-style support.
- Rename has many coupled states: old/new parent sizes, overwritten inode nlink, moved directory parent links, dirty old inode budgeting, and optional whiteout. Any unwind bug can corrupt namespace metadata.
- New normal inodes start as zero-link orphans; callers must relink and journal them correctly or recovery may remove them.
- Deletion paths intentionally continue after `-ENOSPC`; incorrect budget/no-space flag handling can destabilize later budgeting.
- Encrypted no-key names, hashes, and minor hashes must remain consistent with TNC lookup and `readdir()` conversion.

## Test/Build Signals

- Namespace tests should cover create, tmpfile, lookup, hard link, unlink under low space, mkdir/rmdir, mknod, symlink, normal rename, overwrite rename, exchange rename, and whiteout rename.
- Encrypted directory tests should cover no-key lookup, permitted-context checks, encrypted readdir output, encrypted symlink creation, and fscrypt rename/link restrictions.
- Recovery/power-cut tests should target windows between inode creation, orphan addition/removal, journal update, and dentry instantiation.
- Debug builds with `chk_general` should validate directory size/link counts after directory-heavy workloads.
