# Research: sources/linux/fs/ubifs/xattr.c

## Purpose
`xattr.c` implements UBIFS extended attribute support. UBIFS stores each xattr value as a special regular inode with attached data and stores the xattr name as an xentry, similar to a directory entry but keyed as an xattr entry. The file provides VFS xattr handlers, security-label initialization, xattr listing, create/change/remove operations, and purge logic for invalid over-limit xattr counts.

## Important APIs/Data Structures
- Public APIs: `ubifs_xattr_set`, `ubifs_xattr_get`, `ubifs_listxattr`, `ubifs_purge_xattrs`, and `ubifs_init_security`.
- VFS handlers: `ubifs_user_xattr_handler`, `ubifs_trusted_xattr_handler`, optional `ubifs_security_xattr_handler`, and exported `ubifs_xattr_handlers`.
- Helpers: `create_xattr`, `change_xattr`, `iget_xattr`, `remove_xattr`, `ubifs_xattr_remove`, `init_xattrs`, `xattr_get`, and `xattr_set`.
- State used: host and xattr `struct ubifs_inode` fields `xattr_cnt`, `xattr_size`, `xattr_names`, `xattr`, `flags`, `data`, and `data_len`; `struct ubifs_budget_req`; `struct ubifs_dent_node` xentries; `union ubifs_key`.
- Limits: xattr values are capped at `UBIFS_MAX_INO_DATA`, names at `UBIFS_MAX_NLEN`, aggregate list size at `XATTR_LIST_MAX`, and count by `ubifs_xattr_max_cnt(c)`.

## Control Flow
`ubifs_xattr_set` validates size and name length, locks the host `xattr_sem`, looks up an xentry with `xent_key_init` and `ubifs_tnc_lookup_nm`, and then either creates a new xattr inode, changes the existing xattr inode, or returns create/replace errors according to VFS flags. `create_xattr` reserves budget, creates a special inode via `ubifs_new_inode`, disables normal file operations, copies the value into `ui->data`, updates host xattr accounting under `ui_mutex`, optionally sets `UBIFS_CRYPT_FL`, and journals the xentry plus host update with `ubifs_jnl_update`. `change_xattr` budgets two dirty inodes, swaps the in-memory value, updates accounting, and journals the xattr inode before the host inode using `ubifs_jnl_change_xattr`.

`ubifs_xattr_get` performs the matching lookup under a read lock, loads the xattr inode with `iget_xattr`, returns the value length for a null buffer, or copies data after size validation. `ubifs_listxattr` computes the required list size from cached host accounting, walks xentries with `ubifs_tnc_next_ent`, filters internal encryption and unauthorized trusted names, and copies visible names. Removal clears link count on the xattr inode, updates accounting, journals deletion with `ubifs_jnl_delete_xattr`, and lets `iput` delete the inode. Security initialization prefixes LSM-provided names and calls `ubifs_xattr_set` without requiring the new inode to already be locked.

## Dependencies
This file depends on `ubifs.h`, VFS inode/xattr/security APIs, slab allocation, TNC lookup/iteration, UBIFS journal update/delete/change operations, budgeting, inode creation/lookup, and fscrypt name helpers. `CONFIG_UBIFS_FS_SECURITY` conditionally compiles security xattr initialization and the security handler.

## Integration Points
- VFS xattr operations call `xattr_get` and `xattr_set`, which expand namespace prefixes and delegate to UBIFS-specific APIs.
- Encryption uses the internal `UBIFS_XATTR_NAME_ENCRYPTION_CONTEXT` name; creation of that xattr sets the host `UBIFS_CRYPT_FL`, and listing hides it.
- Journal integration is central: create, change, and remove operations must persist both xattr inode data and host inode accounting consistently.
- The TNC/LNC layer caches xentries, so repeated xattr lookups avoid repeated flash reads.

## Risks
- Atomicity depends on correct budgeting and rollback. Error paths manually reverse host counters, flags, and inode state; missed rollback can desynchronize cached and on-flash xattr accounting.
- The purge path is explicitly non-atomic and only runs when `xattr_cnt` exceeds the maximum; failures can leave partial cleanup.
- The internal encryption xattr has the short name `"c"` and must remain hidden from normal listing.
- Lock ordering between `xattr_sem`, `ui_mutex`, inode locks, and journal calls is important; changes can introduce deadlocks or inconsistent writeback.
- `ubifs_listxattr` uses cached name totals for preflight but writes only visible names, so permission filtering and size accounting must remain aligned with VFS expectations.

## Test/Build Signals
- Build signals include `CONFIG_UBIFS_FS_XATTR` and `CONFIG_UBIFS_FS_SECURITY` combinations.
- Functional tests should cover create, replace, get length, get with too-small buffer, remove, list with trusted namespace permissions, security xattr initialization, encrypted inode context creation, and value/name/count/list-size limit failures.
- Power-cut/replay tests are important for create/change/remove because host accounting and xattr inode data must recover together.
