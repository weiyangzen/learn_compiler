# Research: sources/linux/fs/btrfs/export.h

## Purpose
`export.h` declares Btrfs exportfs/NFS support. It exposes the Btrfs file-handle structure, the global `btrfs_export_ops`, and helpers for resolving inode/root identities to dentries and parents.

## Important APIs/Data Structures
- `extern const struct export_operations btrfs_export_ops`: installed by the filesystem to provide export callbacks.
- `struct btrfs_fid`: packed file handle with `objectid`, `root_objectid`, `gen`, optional `parent_objectid`, `parent_gen`, and optional `parent_root_objectid`.
- Public helpers: `btrfs_get_dentry()` and `btrfs_get_parent()`.

## Control Flow
The header has no executable control flow. It defines the packed on-wire/in-memory file-handle layout consumed by `export.c` and makes the export operation table visible to mount/superblock code.

## Dependencies
- Includes Linux exportfs and type definitions.
- Forward-declares `struct dentry` and `struct super_block` for helper prototypes.

## Integration Points
- `export.c` fills `btrfs_export_ops` and implements the declared helpers.
- Superblock setup can reference `btrfs_export_ops` when registering export support.
- NFS/exportfs code indirectly depends on the exact `struct btrfs_fid` layout and callback behavior.

## Risks
- The packed `btrfs_fid` layout is part of persistent file-handle semantics for exports; changing field order or size can break handle decoding.
- Helper declarations expose objectid/root/generation assumptions; callers must pass valid Btrfs root IDs and inode object IDs.

## Test/Build Signals
- Compile signals include correct visibility of `struct export_operations` and matching helper implementations in `export.c`.
- Functional signals include successful export mount, file-handle encode/decode, parent lookup, and stale handle rejection.
