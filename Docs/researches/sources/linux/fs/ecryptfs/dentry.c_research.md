# Research: sources/linux/fs/ecryptfs/dentry.c

## Purpose

`dentry.c` implements eCryptfs dentry operations. Its job is to keep the upper cached dentry synchronized with the lower filesystem and to release the lower dentry reference stored in `d_fsdata`.

## Important APIs/Data Structures

- `ecryptfs_dops` exports `.d_revalidate` and `.d_release` for the eCryptfs superblock.
- `ecryptfs_d_revalidate()` validates an upper dentry by delegating to the lower dentry if the lower filesystem has `DCACHE_OP_REVALIDATE`.
- `ecryptfs_d_release()` drops the lower dentry pointer stored by `ecryptfs_set_dentry_lower()`.
- It relies on inline helpers from `ecryptfs_kernel.h` for upper-to-lower dentry and inode mapping.

## Control Flow

On lookup cache revalidation, the code rejects RCU-walk revalidation with `-ECHILD`, forcing a ref-walk path. If the lower dentry provides a revalidation operation, eCryptfs snapshots the lower dentry name and calls the lower `d_revalidate()` with the lower parent inode. For positive upper dentries, it copies lower inode attributes back to the upper inode and invalidates the upper dentry if the upper link count is zero.

On final dentry release, the code performs `dput(dentry->d_fsdata)`, matching the lower dentry reference installed during lookup/interposition.

## Dependencies

This file depends on dcache/namei APIs, mount/path definitions, `fsstack_copy_attr_all()`, and eCryptfs private mapping helpers. It is intentionally narrow and has no crypto or key dependencies.

## Integration Points

`main.c` installs `ecryptfs_dops` as the default dentry operation table for the mounted superblock. `inode.c` populates `d_fsdata` through `ecryptfs_set_dentry_lower()` during root setup and lookup interposition. Attribute copying here supports coherent results for VFS lookup users and complements the explicit lower attribute synchronization in `inode.c` and `file.c`.

## Risks

Correct reference ownership of `d_fsdata` is critical: missing `dput()` leaks lower dentries, while double release would corrupt references. Revalidation also assumes the lower dentry and lower parent relationship remain meaningful during the call. Returning `-ECHILD` for `LOOKUP_RCU` is conservative but means RCU path walks must fall back to slower lookup.

## Test/Build Signals

Build signals include successful registration of `ecryptfs_dops` and compatibility with the current `d_revalidate` prototype. Runtime signals include repeated lookup/stat of files while lower attributes change, deletion from the lower filesystem, and mount/unmount cycles under dentry pressure. Tests should confirm upper dentries go invalid when lower link count drops and that no lower dentry references leak after unmount.
