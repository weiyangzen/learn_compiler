# Research: sources/linux/fs/xfs/xfs_symlink.c

## Purpose
`xfs_symlink.c` implements XFS symlink read, create, and inactive cleanup paths. It handles both inline symlink targets stored in the inode data fork and remote symlink targets stored in filesystem blocks, while integrating transactions, quotas, parent pointers, directory updates, and health reporting.

## Important APIs/Data Structures
- `xfs_readlink(ip, link)`: validates and copies a symlink target from inline data or remote blocks.
- `xfs_symlink(idmap, dp, link_name, target_path, mode, ipp)`: creates a symlink inode, writes its target, and links it into the parent directory.
- `xfs_inactive_symlink(ip)`: cleans up symlink state when an unlinked symlink inode is inactivated.
- `xfs_inactive_symlink_rmt(ip)`: truncates remote symlink blocks and converts zero-length on-disk state to regular-file mode before freeing remote data.
- Data structures include `struct xfs_icreate_args`, `struct xfs_dir_update`, dquot pointers, transaction pointers, and inode data fork format state.

## Control Flow
`xfs_readlink` rejects shutdown and zapped fork states, locks the inode shared, validates `i_disk_size`, copies inline data directly when `if_format` is local, or delegates remote reading to `xfs_symlink_remote_read`. Corruption marks the inode symlink health bit sick and returns `-EFSCORRUPTED`.

`xfs_symlink` validates target length, allocates disk quota records, determines whether inline storage is sufficient or remote blocks are needed, starts parent pointer context, allocates a create transaction, locks the parent directory, rejects `XFS_DIFLAG_NOSYMLINKS`, allocates and initializes the inode, joins the parent to the transaction, attaches dquots, writes the target, creates the directory entry, optionally marks the transaction synchronous, commits, releases quotas, unlocks inodes, and returns the new inode. Error paths cancel transactions, finish parent context, release dquots, unlock the parent, and release any partially created inode.

`xfs_inactive_symlink` validates the symlink length and returns immediately for inline symlinks because inode freeing removes inline fork state. Remote symlinks are passed to `xfs_inactive_symlink_rmt`, which allocates an itruncate transaction, zeroes size, changes mode to regular file to avoid writing a zero-length symlink, truncates remote blocks, commits, and drops in-memory extent bookkeeping.

## Dependencies
The file depends on XFS inode locking, transactions, directory creation, bmap, quota, parent pointer, deferred operation, remote symlink storage, health, and tracing facilities. It also relies on constants and helpers such as `XFS_SYMLINK_MAXLEN`, `XFS_LITINO`, `xfs_symlink_blocks`, `xfs_symlink_space_res`, `xfs_symlink_write_target`, and `xfs_symlink_remote_truncate`.

## Integration Points
VFS inode operations call into these functions through XFS inode operation tables outside this file. Directory creation integrates through `xfs_dir_create_child`, inode allocation through `xfs_dialloc` and `xfs_icreate`, quota through `xfs_icreate_dqalloc` and `xfs_qm_vop_create_dqattach`, and parent pointers through `xfs_parent_start`/`xfs_parent_finish`. Tracepoints emit readlink, symlink, and inactive symlink events.

## Risks
Lock and transaction ordering is delicate because inode allocation can commit and release locks before the parent is joined. Error paths must avoid leaking dquots, parent pointer state, or partially created inodes. Symlink length validation is critical because VFS consumers expect a valid NUL-terminated target buffer. Remote symlink cleanup intentionally changes mode to regular file after setting length to zero; changing that can allow corrupt zero-length symlinks to hit disk verifiers.

## Test/Build Signals
Runtime signals include creating inline and remote-length symlinks, rejecting overlong or empty targets, enforcing `nosymlinks` directory flags, quota-limited symlink creation, parent pointer enabled creation, synchronous mount behavior, readlink of inline and remote symlinks, and unlink/inactive cleanup of remote symlinks. Fault injection around transaction allocation, inode allocation, directory entry creation, and remote target writes should exercise cleanup paths.
