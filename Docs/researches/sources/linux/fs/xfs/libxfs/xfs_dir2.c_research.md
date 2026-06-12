# Research: sources/linux/fs/xfs/libxfs/xfs_dir2.c

## Purpose
Provides the generic XFS directory interface and directory geometry setup. It dispatches create, lookup, remove, replace, and can-enter operations to shortform, block, leaf, or node implementations; manages directory block growth/shrink; validates names and inode numbers; supports case-insensitive legacy directories; and implements higher-level child create/add/remove/exchange/rename helpers with parent pointer and hook integration.

## Important APIs/Data Structures
- `xfs_name_dot` and `xfs_name_dotdot` are canonical `.` and `..` names.
- `xfs_mode_to_ftype` maps inode mode bits to on-disk dirent file type constants.
- `xfs_da_mount` and `xfs_da_unmount` allocate and release directory and attribute `xfs_da_geometry`.
- `xfs_dir2_format` classifies a directory as shortform, block, leaf, node, or error based on inode fork format and bmap EOF.
- Public directory operations include `xfs_dir_init`, `xfs_dir_createname`, `xfs_dir_lookup`, `xfs_dir_removename`, `xfs_dir_replace`, and `xfs_dir_canenter`.
- Args-based dispatchers include `xfs_dir_createname_args`, `xfs_dir_lookup_args`, `xfs_dir_removename_args`, and `xfs_dir_replace_args`.
- Utility routines include `xfs_dir2_grow_inode`, `xfs_dir2_shrink_inode`, `xfs_dir2_namecheck`, `xfs_dir2_hashname`, and `xfs_dir2_compname`.
- Higher-level update APIs include `xfs_dir_create_child`, `xfs_dir_add_child`, `xfs_dir_remove_child`, `xfs_dir_exchange_children`, and `xfs_dir_rename_children`.

## Control Flow
Mount setup computes geometry for directory and attr forks from the superblock, including v2/v3 header sizes, leaf/free capacities, section block numbers, max extents, and data offsets. Public directory operations allocate and populate `xfs_da_args`, compute the name hash, select the data fork, and call the args dispatcher.

The dispatcher calls `xfs_dir2_format`, which returns shortform if the data fork is local, block if EOF matches one directory block, leaf if EOF reaches the leaf block, and node otherwise. The selected format-specific helper performs the actual add, lookup, remove, or replace.

Growth of data/free directory spaces uses `xfs_dir2_grow_inode`, which picks the lowest block in the requested dir2 space, allocates through DA bmap helpers, returns the directory block number, and extends `i_disk_size` for data blocks. Shrink uses `xfs_dir2_shrink_inode` to unmap blocks, invalidate buffers, and trim directory size if a removed data block was at EOF.

Child update helpers combine low-level dirent operations with inode link counts, timestamps, parent pointer attr updates, whiteout/unlinked-list handling, and optional directory update hooks.

## Dependencies
- Includes XFS platform, format, log format, transaction reservation, mount, inode, transaction, bmap, dir2 private helpers, error tags, health, bmap btree, transaction space, parent pointers, AG, and inode allocation headers.
- Dispatches to shortform, block, leaf, and node directory helper families outside this file.
- Uses bmap APIs for EOF and block allocation/removal decisions.
- Uses parent pointer helpers such as `xfs_parent_addname`, `xfs_parent_removename`, and `xfs_parent_replacename`.
- Optional live hook support depends on XFS hook infrastructure.

## Integration Points
- This file is the primary libxfs directory API consumed by vnode/syscall-facing create, lookup, unlink, link, rename, and exchange paths.
- Geometry created here feeds all DA btree and dir2 block/leaf/free code.
- `xfs_dir2_hashname` and `xfs_dir2_compname` select default or ASCII case-insensitive behavior for all directory formats.
- Child update helpers coordinate directory entries with inode link counts, timestamps, parent pointers, unlinked-list state, and notification hooks.
- `xfs_dir_init` creates the initial `.` and `..` entries through shortform setup.

## Risks
- Format classification depends on inode fork format, bmap EOF, and `i_disk_size`; inconsistencies are treated as corruption.
- Directory mutations must update inode core timestamps and link counts in the right order, especially for cross-directory renames and directory removal.
- Whiteout and unlinked-list handling must preserve AGI/AGF locking order.
- Parent pointer updates are coupled to dirent changes; failures after a dirent mutation can force transaction abort and recovery cleanup.
- Case-insensitive lookup can return an allocated actual-name copy that callers must own and release correctly.

## Test/Build Signals
- Directory fstests covering create, lookup, unlink, link, rename, exchange, whiteout, parent pointers, and case-insensitive directories are key.
- Tests should force all formats: shortform, single-block, leaf, and node directories.
- ENOSPC/no-reservation tests validate `xfs_dir_canenter`, growth, shrink, and fallback behavior.
- Build coverage should include configurations with and without live hooks and parent pointer support.
