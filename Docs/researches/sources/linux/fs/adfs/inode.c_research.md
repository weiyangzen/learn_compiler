# Research: sources/linux/fs/adfs/inode.c

## Purpose
Maps ADFS object metadata into Linux inodes, implements block mapping for file I/O, converts permissions and timestamps, handles setattr, and writes inode metadata back into parent directory entries.

## Important APIs/data structures
- `adfs_get_block()` maps logical file blocks through `__adfs_block_map()` using `ADFS_I(inode)->indaddr`.
- `adfs_aops` wires buffer-head/pagecache operations into VFS file I/O.
- `adfs_atts2mode()` and `adfs_mode2atts()` translate between ADFS attributes and Linux mode bits.
- `adfs_adfs2unix_time()` and `adfs_unix2adfs_time()` convert stamped RISC OS centisecond timestamps.
- `adfs_iget()`, `adfs_setattr()`, and `adfs_write_inode()` are the main exported inode lifecycle/update functions.

## Control flow
`adfs_iget()` creates an inode, copies owner/group defaults from the superblock, stores object and parent IDs in `ADFS_I`, derives mode/time, and installs directory or regular-file operations. Reads call `adfs_get_block()` with `create == 0`; writes use `cont_write_begin()` but creation requests fail because block allocation is not implemented. `adfs_setattr()` validates requested changes, rejects uid/gid changes outside global mount identity, updates size/time/mode fields in memory, and marks the inode dirty. `adfs_write_inode()` packages current inode state into `object_info` and calls `adfs_dir_update()`.

## Dependencies
Depends on `adfs.h` private inode/superblock structures, `__adfs_block_map()`, directory update code, Linux buffer-head/mpage helpers, VFS inode helpers, and RISC OS filetype helpers such as `adfs_filetype()` and `adfs_inode_is_stamped()`.

## Integration points
`super.c` uses `adfs_iget()` for the root inode. `file.c` exposes `.setattr`, directory code uses object metadata, and writeback calls `adfs_write_inode()` through `adfs_sops`.

## Risks
The filesystem is described as inode-less; Linux inode numbers are object IDs and metadata update depends on a stable parent ID. Cross-directory rename and real truncation are called out as unsupported/incomplete. File growth cannot allocate blocks, but VFS write paths still exist, so tests must cover partial writes and failure cleanup. Timestamp conversion clamps to 40-bit centiseconds and uses current time for unstamped objects.

## Test/build signals
Builds with `CONFIG_ADFS_FS`; write paths depend on `CONFIG_ADFS_FS_RW` behavior elsewhere. Runtime signals include correct mode translation under `uid/gid/ownmask/othmask`, stable timestamps for stamped files, correct read block mapping, and directory entry metadata updates after chmod/mtime/size changes.
