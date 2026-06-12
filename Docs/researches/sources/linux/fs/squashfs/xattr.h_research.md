# Research: sources/linux/fs/squashfs/xattr.h

## Purpose
Declares xattr table helpers when SquashFS xattr support is enabled and provides no-xattr fallback behavior when it is not.

## Important APIs/Data Structures
- With `CONFIG_SQUASHFS_XATTR`, declares `squashfs_read_xattr_id_table()` and `squashfs_xattr_lookup()`.
- Without xattr support, inline `squashfs_read_xattr_id_table()` reads enough table header information to report ignored xattrs and returns `-ENOTSUPP`.
- Fallback `squashfs_xattr_lookup()` is a no-op, and `squashfs_listxattr`/`squashfs_xattr_handlers` become `NULL`.

## Control Flow
The fallback path lets mount discover that an image has xattrs, record the xattr table start, print a warning, and continue without exposing them. Enabled builds dispatch to `xattr_id.c` and `xattr.c` implementations.

## Dependencies
Depends on `squashfs_read_table()` and on-disk `struct squashfs_xattr_id_table` from `squashfs_fs.h`. Kconfig controls which branch is compiled.

## Integration Points
Included by `super.c` and `inode.c`. It lets the same mount/inode code compile in xattr-enabled and xattr-disabled builds.

## Risks
Fallback behavior intentionally drops xattrs, which can surprise users expecting security labels or metadata. Enabled and disabled prototypes/macros must stay aligned with call sites.

## Test/Build Signals
Build with and without `CONFIG_SQUASHFS_XATTR`. In disabled builds, mounting xattr-bearing images should continue with an ignore warning; enabled builds should expose xattr handlers.
