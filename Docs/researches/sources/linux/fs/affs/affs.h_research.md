# Research: sources/linux/fs/affs/affs.h

## Purpose
Central private header for AFFS. It defines in-memory inode/superblock state, mount flags, on-disk access macros, cross-file function declarations, and inline block/locking helpers.

## Important APIs/data structures
- `struct affs_inode_info` extends VFS inodes with open counts, link/ext locks, metadata buffers, extension-block caches, protection bits, allocation state, and `mmu_private`.
- `struct affs_sb_info` stores partition geometry, root block/cache, bitmap state, mount flags, uid/gid/mode overrides, symlink prefixes, and delayed superblock flush work.
- `AFFS_HEAD()`, `AFFS_TAIL()`, `AFFS_BLOCK()`, and related macros map buffer data to Amiga on-disk structures.
- Mount flags such as `SF_INTL`, `SF_OFS`, `SF_MUFS`, `SF_SETUID`, `SF_SETGID`, and `SF_NO_TRUNCATE` control behavior.
- Inline helpers validate block ranges, read/get/zero buffers, adjust checksums, and lock link/dir/extent state.

## Control flow
Most logic is inline guard/control flow: block helpers reject numbers outside the reserved-to-partition range; lock helpers wrap mutexes with the correct nesting; checksum adjusters update stored checksum deltas after pointer changes.

## Dependencies
Includes Linux VFS, buffer-head, mutex, workqueue, and AFFS on-disk layout definitions from `amigaffs.h`.

## Integration points
All AFFS `.c` files include this header. It is the contract between mount, inode, file, directory, name, symlink, bitmap, and Amiga structure helper code.

## Risks
The macros assume valid buffer sizes and on-disk layout offsets; incorrect `s_hashsize` or blocksize would make table/tail access unsafe. Lock ordering between link, directory, and extent locks must remain consistent. Mount flag names are token-pasted, so flag renames affect many call sites.

## Test/build signals
Compile coverage with `CONFIG_AFFS_FS` validates declarations. Runtime signals are broad: safe invalid-block rejection, correct checksum updates, no lockdep issues around directory/link operations, and stable metadata buffer syncing.
