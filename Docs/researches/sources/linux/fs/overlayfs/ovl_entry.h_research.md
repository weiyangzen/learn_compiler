# Research: sources/linux/fs/overlayfs/ovl_entry.h

## Purpose
`ovl_entry.h` defines the main overlayfs per-mount, per-layer, per-dentry, and per-inode private structures used by the rest of overlayfs. It is the compact ownership model for layer stacks, upper/lower paths, mount configuration, and overlay inode state.

## Important APIs/Data Structures
Key structures are `struct ovl_config`, `struct ovl_sb`, `struct ovl_layer`, `struct ovl_path`, `struct ovl_entry`, `struct ovl_fs`, and `struct ovl_inode`. Inline helpers expose lower-layer counts and stacks (`ovl_numlower()`, `ovl_lowerstack()`, `ovl_lowerdata()`), upper mount/idmap lookup, superblock private data (`OVL_FS()`), inode private data (`OVL_I()`), dentry-to-entry mapping (`OVL_E()`), and upper dentry dereference.

## Control Flow
The structures are populated at mount time by `params.c` and `super.c`, attached to overlay inodes by inode lookup/creation, and later read by lookup, readdir, copy-up, xattr, and export paths. `struct ovl_entry` stores a flexible lower stack for each overlay inode, while `struct ovl_inode` stores upper alias, flags, redirect strings, directory cache or lowerdata redirect, lock, and version state.

## Dependencies
The file depends on VFS `struct super_block`, `struct vfsmount`, `struct dentry`, `struct inode`, Linux counted flexible arrays, credentials indirectly through `ovl_fs`, and the rest of overlayfs honoring the reference ownership implied by these fields.

## Integration Points
`super.c` allocates `ovl_fs`, `ovl_layer`, `ovl_sb`, and root `ovl_entry` state. `namei.c` creates per-dentry lower stacks. `util.c` implements accessors and memory management. `readdir.c` stores directory caches in `ovl_inode`. `xattrs.c` and copy-up code find real upper/lower dentries through these structures.

## Risks
Lifetime mistakes around `__upperdentry`, lower stack dentries, mount references, traps, and redirect strings can produce leaks or use-after-free. The first member of `struct ovl_layer` is intentionally `mnt` because `ovl_free_fs()` relies on it; reordering is dangerous. `d_fsdata` stores dentry flags through `OVL_E_FLAGS()`, so flag handling must not conflict with unrelated dentry private data.

## Test/Build Signals
Builds should catch structure and inline API mismatches across all overlayfs objects. Runtime validation should stress mount/unmount, copy-up, hardlink/index use, directory cache invalidation, lowerdata redirects, and debug builds with `CONFIG_OVERLAY_FS_DEBUG` to catch wrong superblock ownership.
