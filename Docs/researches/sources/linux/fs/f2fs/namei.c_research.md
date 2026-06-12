# Research: sources/linux/fs/f2fs/namei.c

## Purpose

`namei.c` implements F2FS VFS namespace operations: create, lookup, link, unlink, symlink, mkdir, rmdir, mknod, tmpfile, whiteout, rename, parent lookup, and inode-operation tables. It also handles new-inode initialization details such as NID allocation, inherited flags, encryption setup, quota initialization, compression inheritance, inline feature flags, and extension-based hot/cold classification.

## Important APIs/data structures

- `f2fs_update_extension_list()` mutates hot/cold extension lists stored in the raw superblock.
- `f2fs_new_inode()` is the central inode constructor. It allocates a NID, initializes ownership, timestamps, generation, quota/project state, fscrypt state, inline xattr/dentry/data flags, compression flags, extent tree, and F2FS inode flags.
- VFS operation handlers include `f2fs_create()`, `f2fs_lookup()`, `f2fs_link()`, `f2fs_unlink()`, `f2fs_symlink()`, `f2fs_mkdir()`, `f2fs_mknod()`, `f2fs_tmpfile()`, `f2fs_rename2()`, and `f2fs_get_parent()`.
- Rename helpers split normal rename/whiteout handling (`f2fs_rename()`) from exchange rename (`f2fs_cross_rename()`).
- Operation tables are `f2fs_dir_inode_operations`, `f2fs_symlink_inode_operations`, `f2fs_encrypted_symlink_inode_operations`, and `f2fs_special_inode_operations`.

## Control flow

Most mutating namespace operations start by rejecting checkpoint errors and checking checkpoint readiness where needed, then initialize quotas for affected inodes/directories. New object creation calls `f2fs_new_inode()`, assigns inode operations/address-space operations, enters `f2fs_lock_op()`, updates directory entries, releases the operation lock, finalizes NID allocation with `f2fs_alloc_nid_done()`, instantiates the dentry, optionally syncs dirsync parents, and calls `f2fs_balance_fs()`.

Lookup prepares an F2FS filename, searches directory entries, loads the target inode with `f2fs_iget()`, rejects zero-link corruption, validates encryption context compatibility, and returns through `d_splice_alias()`. Unlink finds the entry, validates link counts, acquires orphan capacity, deletes the entry, invalidates casefolded dentries when needed, and performs dirsync flushes.

Rename first validates project inheritance, encryption, quotas, and source entries. Normal rename either overwrites an existing target with orphan handling or adds a new target entry, then deletes the old entry, adjusts parent pointers and directory link counts, and handles whiteout creation if requested. Exchange rename locates both entries and parent `..` entries, swaps links, updates pino/link counts, and records strict-fsync transition directories.

## Dependencies

This file depends on F2FS core helpers from `f2fs.h`, node allocation from `node.h`, segment balancing from `segment.h`, xattr/ACL hooks, fscrypt, quota APIs, VFS dentry/inode helpers, Unicode casefolding behavior, tracepoints, and mount options such as inline data, inline xattr, compression, fsync mode, dirsync, and extension identification.

## Integration points

`namei.c` is the VFS entry point for F2FS directory behavior. It integrates with `node.c` through `f2fs_alloc_nid()`, `f2fs_alloc_nid_done()`, and failed inode cleanup paths. It integrates with directory code through entry lookup/add/delete helpers, with recovery through orphan inode and strict-fsync transition tracking, with compression through new-inode compression context setup, and with encryption through fscrypt prepare/encrypt/get-link paths.

## Risks

- Correct pairing of NID allocation, `f2fs_alloc_nid_done()`, and failed-inode cleanup is critical to avoid leaking or reusing node IDs.
- Rename and whiteout flows have many folio and inode references; error paths must put folios and drop temporary inodes exactly once.
- Casefolded directories intentionally avoid negative dentry caching in lookup and invalidate on unlink; changing this can create stale-name behavior.
- Project quota inheritance can reject cross-project links or renames with `-EXDEV`.
- Extension-list mutation shifts raw-super arrays and must preserve cold/hot ordering and counts.
- In the local source snapshot, `f2fs_new_inode()` contains a duplicated `fi = F2FS_I(inode);` assignment. It is harmless but is a code-quality signal to watch during diffs.

## Test/build signals

Build coverage should include fscrypt, quotas, project quotas, compression, Unicode/casefolding, tmpfile, whiteout, and rename exchange configurations. Runtime tests should cover create/link/unlink, encrypted symlinks, mkdir/rmdir link counts, tmpfile orphan cleanup, same-directory and cross-directory rename, overwrite rename, `RENAME_WHITEOUT`, `RENAME_EXCHANGE`, dirsync parents, and extension-based compression/hot-cold classification. Tracepoints `trace_f2fs_lookup_*`, `trace_f2fs_new_inode`, and `trace_f2fs_rename_*` provide useful execution signals.
