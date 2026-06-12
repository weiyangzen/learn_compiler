# Research: sources/linux/fs/hpfs/hpfs_fn.h

## Purpose
This header provides HPFS internal state structures, inline helpers, constants, function prototypes, and the filesystem-wide locking contract.

## Important APIs and Data Structures
`struct hpfs_inode_info` stores per-inode HPFS state such as directory dnode numbers, extent cache, EA flags, dirty state, and readdir positions. `struct hpfs_sb_info` stores mount state, bitmap locations, directory-band parameters, default uid/gid/mode, check/error/EA options, code-page tables, hotfix maps, and the global mutex. `struct quad_buffer_head` represents four 512-byte buffers plus a contiguous data pointer.

## Control Flow
Inline helpers walk dnode dirents, EA lists, and bitmaps; convert local HPFS time to Unix time and back; and acquire/release/assert the global HPFS mutex. Prototypes group implementation files by role, making internal cross-file calls explicit.

## Dependencies
The header includes Linux mutex, pagemap, buffer-head, slab, signal, block-device, and unaligned helpers, plus `hpfs.h` for on-disk layouts. It references functions implemented by the listed files and by superblock/ioctl code outside this work item.

## Integration Points
Every HPFS implementation file includes this header. It is the shared contract for allocation, anode, buffer, dentry, directory, dnode, EA, file, inode, map, name, namei, and superblock code.

## Risks
The global-lock rule is central: VFS entry points must call `hpfs_lock()` before helpers that assume serialized access. Inline pointer arithmetic on dirents and EAs trusts validated on-disk lengths; callers must map and validate structures before iterating. Prototype drift would break many internal modules.

## Test and Build Signals
Build signals include all HPFS objects compiling against the prototypes and inline helpers. Runtime signals include lockdep or warning coverage for `hpfs_lock_assert()`, correct timezone conversion, and stable cross-file behavior for directory, EA, and allocation operations.
