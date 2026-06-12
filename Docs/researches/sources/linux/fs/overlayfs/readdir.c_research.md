# Research: sources/linux/fs/overlayfs/readdir.c

## Purpose
`readdir.c` implements overlayfs directory opening, merged and real directory iteration, readdir caching, inode number translation, whiteout filtering, empty-directory checks, upper whiteout cleanup, d_type probing, and work/index directory cleanup.

## Important APIs/Data Structures
Important APIs include `ovl_dir_operations`, `ovl_dir_real_file()`, `ovl_check_empty_dir()`, `ovl_cleanup_whiteouts()`, `ovl_cache_free()`, `ovl_dir_cache_free()`, `ovl_check_d_type_supported()`, `ovl_workdir_cleanup()`, and `ovl_indexdir_cleanup()`. Core internal structures are `struct ovl_cache_entry`, `struct ovl_dir_cache`, `struct ovl_readdir_data`, `struct ovl_dir_file`, and `struct ovl_readdir_translate`.

## Control Flow
`ovl_dir_open()` opens the real upper or lower directory selected by `ovl_path_real()` and records whether direct iteration is possible. `ovl_iterate()` resets stale caches at position zero, switches to overlay credentials, then either iterates a real directory directly, translates inode numbers for a real directory, or emits from a merged cache. Merged caches are built by walking layers with `ovl_path_next()`, inserting names into an rb-tree to suppress lower duplicates, filtering whiteouts, applying casefolded comparisons, and deferring some inode number updates until emission.

## Dependencies
The file depends on VFS `iterate_dir()`, file operations, rbtrees, Unicode casefolding, overlay path/type helpers, copy-up/version helpers from `util.c`, whiteout and xattr helpers, and upper cleanup primitives from `dir.c`. It also uses mount idmaps for real lookups and `ovl_sync_status()` for directory fsync.

## Integration Points
`super.c` probes upper/work filesystem `d_type` support through `ovl_check_d_type_supported()` and cleans work/index dirs through this file. `dir.c` uses `ovl_check_empty_dir()` and `ovl_cleanup_whiteouts()` for rmdir semantics. `namei.c` and `util.c` provide path stacks, whiteout/xwhiteout state, and directory versioning that controls cache validity.

## Risks
Directory offsets and inode numbers must remain reasonably stable while hiding whiteouts and lower duplicates. Cache invalidation relies on `ovl_inode_version_get()` under inode lock. Xwhiteout detection can require full lookup of regular files. Impure directory caches are not refcounted like merged caches and must be freed carefully. Workdir/index cleanup must avoid deleting incompatible feature markers incorrectly.

## Test/Build Signals
Tests should cover merged readdir ordering, duplicate lower names, whiteouts and overlay.whiteout xattrs, casefolded layer names, xino inode remapping and overflow warnings, impure upper directories, seekdir/telldir behavior, rmdir empty checks, index cleanup, and upper filesystems with missing `d_type` support.
