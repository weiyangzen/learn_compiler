# Research: sources/linux/fs/ntfs3/ntfs_fs.h

## Purpose
`ntfs_fs.h` defines the NTFS3 in-memory state model and the internal API surface shared across the driver. It connects the on-disk structures from `ntfs.h` to VFS objects, mount options, MFT records, run lists, indexes, bitmaps, compression contexts, security state, and xattr/ACL entry points.

## Important APIs/Data Structures
- `struct ntfs_mount_options` stores parsed mount options such as uid/gid, masks, `discard`, `force`, `windows_names`, `nocase`, `prealloc`, and `delalloc`.
- `struct runs_tree` stores VCN-to-LCN extents as a dynamically sized array.
- `struct wnd_bitmap` stores allocation bitmap state, free-space windows, optional extent trees, and MFT zone bounds.
- `struct ntfs_index` models index allocation/bitmap run state and index block geometry.
- `struct ntfs_sb_info` is the primary superblock-private state, including cluster geometry, MFT metadata, volume metadata, allocation bitmap, special system files, security/reparse/object-id indexes, compression contexts, options, and proc state.
- `struct mft_inode` wraps one loaded MFT record and its buffers.
- `struct ntfs_inode` extends Linux `struct inode` with base/subrecord MFT state, data runs, directory index state, attribute-list state, flags, timestamps, and locking.
- Function declarations expose the driver's major subsystems: attributes, attr lists, directories, files, MFT records, run lists, indexes, inode operations, bitmap allocation, security, reparse/object-id handling, xattrs, compression, and superblock helpers.

## Control Flow
This file provides declarations and inline helpers rather than long algorithms. Runtime control flow in the driver typically starts from VFS entry points, reaches `ntfs_sb_info` through `ntfs_sb()` and `ntfs_inode` through `ntfs_i()`, then uses the declared subsystem APIs. Inline helpers handle common conversions, locking, delayed-allocation counters, run lifecycle, bitmap sizing, time conversions, and feature checks.

## Dependencies
The header depends on many kernel APIs: block devices, buffer heads, filesystems, page cache, rbtree, rwsem, slab, time, uid/gid, and architecture division/page helpers. It includes local `debug.h` and `ntfs.h`, making it the bridge between kernel VFS types and NTFS disk structures.

## Integration Points
- `super.c` allocates and initializes `ntfs_sb_info`, mount options, inode cache objects, and superblock operations declared here.
- `record.c` implements the declared `mi_*` MFT-record functions.
- `run.c` implements the declared `run_*` mapping functions.
- `upcase.c` implements name comparison/hash helpers declared here.
- `xattr.c` implements ACL and xattr functions declared here.
- Other NTFS3 files use this header as the shared internal contract for allocation, logging, directory lookup, inode creation, security, and compression.

## Risks
- This header is a high-coupling internal ABI; changing a structure or inline helper can affect most of NTFS3.
- Locking helpers use nested mutex classes. Callers must choose the correct helper to avoid lockdep issues and real deadlocks.
- Inline arithmetic helpers rely on initialized geometry masks and shifts; early mount paths must populate `ntfs_sb_info` before use.
- `runs_tree` is array-backed with a maximum-size warning, so fragmented files can stress allocation, consolidation, and memory use.
- Conditional declarations under ACL, compression, and 64-bit cluster options need matching compile coverage.

## Test/Build Signals
- Successful builds under `CONFIG_NTFS3_FS_POSIX_ACL`, `CONFIG_NTFS3_LZX_XPRESS`, and `CONFIG_NTFS3_64BIT_CLUSTER` are important.
- Lockdep, xfstests for NTFS mount/read/write, sparse/compressed files, ACLs, xattrs, and delayed allocation should cover the contracts exposed here.
- Remount and shutdown tests should verify `ntfs_sb_info` lifecycle and option swapping.
