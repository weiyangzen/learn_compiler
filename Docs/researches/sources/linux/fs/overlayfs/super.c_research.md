# Research: sources/linux/fs/overlayfs/super.c

## Purpose
`super.c` registers the overlay filesystem type and builds, validates, initializes, syncs, and tears down overlayfs superblocks. It owns upper/work/index setup, layer cloning, trap creation, fsid/xino decisions, root inode construction, dentry operations, and module init/exit.

## Important APIs/Data Structures
Important APIs include `ovl_fill_super()`, the file-system type `ovl_fs_type`, super operations `ovl_super_operations`, dentry operations, and module init/exit. Key helpers include `ovl_get_upper()`, `ovl_get_workdir()`, `ovl_make_workdir()`, `ovl_get_indexdir()`, `ovl_get_layers()`, `ovl_get_lowerstack()`, `ovl_check_overlapping_layers()`, and `ovl_get_root()`.

## Control Flow
`ovl_fill_super()` verifies user namespace consistency, installs dentry operations, prepares creator credentials, and runs `ovl_fill_super_creds()` under overlay credentials. The fill path verifies parameters, allocates layers/config arrays, initializes xino assumptions and super operations, clones the upper mount if present, creates/probes workdir, builds lower layer private mounts, optionally initializes persistent UUID and indexdir, checks overlaps, selects export operations, sets superblock flags, and creates the root dentry/inode. Failure paths free `ovl_entry` or the whole `ovl_fs`.

## Dependencies
The file depends on VFS superblock, mount, statfs, exportfs, fs_context, xattr, ACL, and file APIs. It integrates heavily with `params.c` for parsed mount context, `util.c` for credentials/traps/inuse/xattr/UUID/sync helpers, `namei.c` for origin/index verification, `readdir.c` for workdir/index cleanup, and inode/copy-up/dir implementations for root and workdir objects.

## Integration Points
`ovl_fs_type` is the kernel registration point for mounting `overlay`. Super operations call back into `ovl_show_options()`, `ovl_sync_status()`, and directory cache cleanup. Dentry operations provide `d_real()` and revalidation to the VFS. Workdir/index setup controls whether overlay remains writable, supports NFS export, and uses persistent inode numbering.

## Risks
Mount validation must prevent overlapping layers, upper/work reuse, unsupported upper filesystems, and excessive stack depth. Workdir feature probes can silently force readonly or disable features, so warnings and config updates must stay consistent. Persistent UUID and xino selection affect stable inode numbers. Creator credentials and capability lowering affect security boundaries and quota behavior.

## Test/Build Signals
Tests should mount lower-only, read-write upper/work, volatile, index, NFS export, xino, UUID, metacopy, userxattr, and casefold overlays. Failure tests should cover readonly upper, missing workdir, overlapping layers, in-use upper/work, unsupported xattrs, missing tmpfile/rename-whiteout/d_type, bad indexdir, stack-depth overflow, and module load/unload.
