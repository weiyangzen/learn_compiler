# Research: sources/linux/fs/ubifs/ioctl.c

## Purpose
`ioctl.c` implements UBIFS support for ext2-style inode file flags through the VFS fileattr interface and routes fscrypt ioctls to generic encryption helpers. It translates between user-visible `FS_*_FL` bits, UBIFS inode flags, and VFS `inode->i_flags`.

## Important APIs and Data Structures
- `UBIFS_SETTABLE_IOCTL_FLAGS` limits mutable flags to compression, sync, append, immutable, and directory-sync.
- `UBIFS_GETTABLE_IOCTL_FLAGS` adds `FS_ENCRYPT_FL` to the gettable flag mask.
- `ubifs_set_inode_flags()` maps `struct ubifs_inode::flags` to VFS flags `S_SYNC`, `S_APPEND`, `S_IMMUTABLE`, `S_DIRSYNC`, and `S_ENCRYPTED`.
- `ioctl2ubifs()` and `ubifs2ioctl()` translate flag bitsets between ioctl-visible and UBIFS-internal representations.
- `setflags()` budgets inode dirtiness, updates flags under `ui_mutex`, marks the inode dirty, releases budget when appropriate, and forces writeback for synchronous inodes.
- `ubifs_fileattr_get()` and `ubifs_fileattr_set()` implement VFS file attribute get/set callbacks.
- `ubifs_ioctl()` and `ubifs_compat_ioctl()` handle fscrypt ioctl commands.

## Control flow
For fileattr reads, UBIFS rejects special dentries with `-ENOTTY`, translates UBIFS flags to ioctl flags, and fills the VFS fileattr object. For fileattr writes, it rejects special dentries and unsupported fsx-style attributes, rejects unknown bits, masks to settable flags, clears `FS_DIRSYNC_FL` for non-directories, and calls `setflags()`.

`setflags()` reserves budget for a dirtied inode, locks the UBIFS inode mutex, replaces only the settable internal flag bits, refreshes VFS inode flags, updates ctime, marks the inode dirty for synchronous writeback, and releases the budget immediately if the inode was already dirty. If the resulting inode is synchronous, it calls `write_inode_now()`.

The ioctl dispatcher only accepts fscrypt commands. Setting an encryption policy first calls `ubifs_enable_encryption()` and then delegates to `fscrypt_ioctl_set_policy()`. Other encryption ioctls are forwarded to generic fscrypt handlers. Compat ioctl filters the same command set and converts the pointer via `compat_ptr()`.

## Dependencies
- Uses Linux VFS fileattr, mount/idmap, compat, and fscrypt interfaces.
- Uses UBIFS inode state through `ubifs_inode()`, `struct ubifs_inode::flags`, `ui_mutex`, `ui->dirty`, and `ui->data_len`.
- Uses UBIFS budgeting helpers `ubifs_budget_space()` and `ubifs_release_budget()`.
- Uses inode writeback helpers `mark_inode_dirty_sync()` and `write_inode_now()`.

## Integration points
- Called from UBIFS inode/file operations for file attribute get/set and ioctl dispatch.
- `ubifs_set_inode_flags()` is also a synchronization point for other inode loading or mutation code that needs VFS flags to match stored UBIFS flags.
- Compression flag changes affect later data-node writes in `journal.c`, which checks `UBIFS_COMPR_FL`.
- Encryption ioctl support integrates with UBIFS encryption enablement and generic fscrypt policy/key management.

## Risks
- The settable/gettable masks must remain consistent with `ioctl2ubifs()` and `ubifs2ioctl()` or userspace may observe or set unsupported flags.
- Budget handling depends on whether the inode was already dirty; incorrect release behavior can skew UBIFS space budgeting.
- `FS_DIRSYNC_FL` must be suppressed for non-directories to avoid exposing unsupported VFS semantics.
- Encryption flags are gettable but not settable through fileattr; policy changes must go through fscrypt ioctls.

## Test/build signals
- Build coverage should include normal and `CONFIG_COMPAT` ioctl paths plus fscrypt-enabled UBIFS.
- Fileattr tests should check supported flags, unknown flags, special files, non-directory `FS_DIRSYNC_FL`, ctime update, and sync writeback.
- Encryption ioctl tests should cover set/get policy, key add/remove/status, nonce retrieval, and compat pointer routing.
- Space-budget tests should verify flag changes when the inode is clean versus already dirty.
