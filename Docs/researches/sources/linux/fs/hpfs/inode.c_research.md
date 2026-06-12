# Research: sources/linux/fs/hpfs/inode.c

## Purpose
This file initializes, reads, writes, sets attributes for, flushes, and evicts HPFS inodes.

## Important APIs and Data Structures
Public functions include `hpfs_init_inode()`, `hpfs_read_inode()`, `hpfs_write_inode()`, `hpfs_write_inode_nolock()`, `hpfs_setattr()`, `hpfs_write_if_changed()`, and `hpfs_evict_inode()`. It uses fnodes, directory entries, EA-backed UID/GID/MODE/DEV metadata, and inode-private flags for EA presence and dirty state.

## Control Flow
Initialization fills defaults from mount options and clears HPFS-private caches. Reading maps the fnode, applies EA metadata when enabled, recognizes symlink and special-file EAs, and sets file or directory operation tables. Writing maps the fnode and parent dirent, updates sizes, timestamps, read-only flags, EA sizes, and EA metadata, then marks buffers dirty. Setattr validates root and UID/GID limits, disallows extension via ATTR_SIZE, truncates when shrinking, copies attributes, and writes the inode.

## Dependencies
The file depends on fnode mapping, dnode counting, EA get/set helpers, file/directory operation tables, symlink aops, device encoding helpers, user namespace conversion, and the global HPFS lock.

## Integration Points
`dir.c` initializes inodes during lookup. `namei.c` initializes and writes newly created inodes. `file.c` calls write/truncate behavior through release and setattr paths. Eviction removes fnodes and associated allocation when link count reaches zero.

## Risks
EA-backed Unix metadata is optional and constrained to 16-bit UID/GID values. Root inode metadata is not written through this path. Parent inode lookup during write can fail and prevent metadata persistence. Setattr disallows file growth, so callers must extend files through write paths.

## Test and Build Signals
Runtime signals include lookup of regular files, directories, symlinks, and special files; chmod/chown/truncate behavior; persisted timestamps and read-only flags; EA metadata round-trips; and deletion freeing fnodes after link count drops to zero.
