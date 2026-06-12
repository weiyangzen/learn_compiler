# Research: sources/linux/fs/ufs/ufs.h

## Purpose
This header defines UFS in-memory private state, mount option flags, debug macros, exported intra-filesystem prototypes, and small helpers that connect VFS `struct super_block`/`struct inode` objects to UFS-private data.

## Important APIs/Data Structures
`struct ufs_sb_info` is the live per-superblock state with private superblock info, cylinder summaries, byte order, UFS flavor, error policy, cylinder-group cache arrays, delayed sync work, and locks. `struct ufs_inode_info` embeds `struct inode` and stores direct/indirect block pointers, fast symlink storage, flags, shadow fields, truncation synchronization, metadata seqlock, and lookup hints.

The header defines `UFS_MOUNT_ONERROR_*` policies, `UFS_MOUNT_UFSTYPE_*` flavor flags, `UFSD()` debug logging, prototypes for allocation, inode, directory, file, superblock, and cylinder helpers, plus `UFS_SB()` and `UFS_I()` accessors.

## Control Flow
The file has no runtime control flow beyond inline helpers. `UFS_SB()` returns `sb->s_fs_info`, `UFS_I()` uses `container_of()` to recover UFS-private inode state, and `ufs_dtog()`/`ufs_dtogd()` compute cylinder group numbers and offsets using `do_div()` against `s_fpg`.

## Dependencies
This header depends on Linux VFS types, delayed work, locks, and UFS private structures declared in `ufs_fs.h`. It binds together functions implemented by UFS source files such as balloc, cylinder, dir, file, ialloc, inode, namei, and super.

## Integration Points
Every UFS implementation file includes this header to share private state and cross-file APIs. Mount option flags set in `super.c` influence utility, directory, inode, and allocation logic through `s_flags` and `s_flavour`. Operation-table prototypes let VFS-facing setup code assign file and directory behavior.

## Risks
Because this header defines central private structures, layout changes affect allocation, inode-cache construction, fast symlink usercopy ranges, and all UFS code that accesses block pointers. The flavor and error-policy bitmasks must stay aligned with parser tables in `super.c`. Arithmetic helpers rely on valid `s_fpg` geometry.

## Test/Build Signals
Build signals include successful compilation of all UFS translation units against these prototypes and structure layouts. Runtime signals include inode allocation/free, fast symlink handling, cylinder group computations, debug builds with `CONFIG_UFS_DEBUG`, and mount-option parsing for all declared flavors and error modes.
