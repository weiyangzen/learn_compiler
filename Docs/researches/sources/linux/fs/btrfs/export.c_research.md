# Research: sources/linux/fs/btrfs/export.c

## Purpose
`export.c` implements Btrfs exportfs/NFS file-handle operations. It encodes inode and parent identity into Btrfs-specific file handles, resolves handles back to dentries across subvolumes, finds parents, and returns names for reconnecting paths.

## Important APIs/Data Structures
- `struct btrfs_fid`: packed file identifier containing inode objectid/root/generation plus optional parent objectid/generation and parent root objectid.
- File-handle sizes: `BTRFS_FID_SIZE_NON_CONNECTABLE`, `BTRFS_FID_SIZE_CONNECTABLE`, and `BTRFS_FID_SIZE_CONNECTABLE_ROOT`.
- Export operation callbacks: `btrfs_encode_fh()`, `btrfs_fh_to_dentry()`, `btrfs_fh_to_parent()`, `btrfs_get_parent()`, and `btrfs_get_name()`.
- Public helpers: `btrfs_get_dentry()` and `btrfs_get_parent()`.
- `btrfs_export_ops` wires the callbacks into `struct export_operations`.

## Control Flow
`btrfs_encode_fh()` validates the caller-provided handle length, records inode objectid, root objectid, and generation, and optionally records parent identity. If the parent belongs to a different root/subvolume, it emits the larger handle variant with `parent_root_objectid`.

`btrfs_get_dentry()` rejects reserved objectids, gets the requested filesystem root with reference checking, igets the inode, verifies generation when supplied, and returns a dentry alias or `-ESTALE`.

`btrfs_fh_to_dentry()` and `btrfs_fh_to_parent()` validate handle type/length, extract objectid/root/generation, and delegate to `btrfs_get_dentry()`. `btrfs_get_parent()` looks up either an inode reference or root backreference, handles subvolume root parents specially, and returns the parent dentry. `btrfs_get_name()` verifies the parent is a directory, locates the inode/root reference item, reads the stored name from the leaf, and null-terminates it for exportfs reconnect.

## Dependencies
- Linux exportfs/VFS: `struct inode`, `struct dentry`, `struct fid`, `d_obtain_alias()`, fileid constants, and mode checks.
- Btrfs root/inode helpers from `ctree.h`, `disk-io.h`, `btrfs_inode.h`, `accessors.h`, and `super.h`.
- Tree search and extent-buffer access for inode refs and root backrefs.

## Integration Points
- Exported through `btrfs_export_ops`, consumed by the VFS exportfs layer.
- Uses `disk-io.c` root lookup and `btrfs_iget()` to resolve handles into live inodes.
- Integrates with subvolume semantics by storing both file root and parent root when handles cross roots.

## Risks
- Stale-handle detection depends on inode generation; missing or mismatched generation must return `-ESTALE`.
- Cross-subvolume parent handling requires correct `parent_root_objectid` sizing and validation.
- Tree search paths assume specific backref/item layouts; corrupted or unexpected keys return errors such as `-EUCLEAN`, `-ENOENT`, or `-EINVAL`.
- `btrfs_get_name()` relies on the exportfs-provided buffer being large enough for the name plus terminator, as is conventional for `get_name` callbacks.

## Test/Build Signals
- Build signals include `btrfs_export_ops` matching `struct export_operations` and fileid constants being available.
- Runtime tests should cover NFS export of regular files, reconnecting disconnected dentries, stale generation handles, subvolume-root handles, and parent lookup across subvolume boundaries.
