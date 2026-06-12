# Research: sources/linux/fs/afs/dynroot.c

## Purpose
`dynroot.c` implements the synthetic AFS dynamic root directory. It exposes known cells as directories, dotted cell names as read/write mounts, and `@cell`/`.@cell` symlinks to the workstation cell when configured.

## Important APIs and data structures
- `afs_dynroot_iget_root()` creates the synthetic root inode.
- `afs_dynroot_lookup()` handles lookup of `@cell`, `.@cell`, and cell names.
- `afs_dynroot_readdir()` emits dots, optional workstation-cell symlinks, and cell entries.
- `afs_iget_pseudo_dir()` creates pseudo automount directories for cells.
- `afs_dynroot_inode_operations`, `afs_dynroot_dentry_operations`, and `afs_dynroot_file_operations` publish synthetic VFS behavior.
- `net->cells_dyn_ino` maps dynamic inode numbers to `struct afs_cell`.

## Control flow
Root inode creation uses `iget5_locked()` with pseudo FIDs and initializes a read-only directory inode with no backing netfs request ops. Lookup rejects creation, enforces AFS name length, creates special symlink inodes for `@cell` names, or resolves a cell with `afs_lookup_cell()` and creates an automount pseudo-directory. Readdir emits `@cell` and `.@cell` when a workstation cell exists, then walks the cell IDR under `cells_lock` and emits undotted/dotted names in paired positions.

## Dependencies
This file depends on `internal.h`, VFS/namei, and DNS resolver support indirectly through cell lookup. It uses AFS cell lifetime helpers, net namespace cell locks, automount dentry operations, `netfs_inode_init()` for pseudo inodes, and standard dcache splice/delete/release hooks.

## Integration points
The superblock code uses `afs_dynroot_iget_root()` for dynamic-root mounts. Dentries use `afs_d_automount()` so pseudo cell directories become real AFS mounts. `@cell` symlinks derive their target from `net->ws_cell`. Dentry release drops the cell reference stored in `d_fsdata`.

## Risks
Pseudo inode numbering must avoid collisions with special entries and stay under `INT_MAX`. The dotted name path intentionally uses `cell->name - 1`, so it relies on cell names being allocated with a leading dot slot. RCU pathwalk for `@cell` cannot take a delayed reference. Cell removal/death must be skipped during readdir to avoid exposing stale mountpoints.

## Test/build signals
Build signals include exported dynroot operations referenced from superblock and mount code. Runtime signals include `ls /afs` showing cell and `.cell` entries, `@cell` symlink resolving only when `ws_cell` is set, automounts firing on cell directory access, and dentry release correctly unusing cell references.
