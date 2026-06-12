# Research: sources/linux/fs/squashfs/xattr.c

## Purpose
Implements SquashFS extended attribute listing and retrieval for user, trusted, and security namespaces.

## Important APIs/Data Structures
- `squashfs_listxattr()` enumerates xattr names for an inode.
- `squashfs_xattr_get()` scans xattr entries and returns a value by namespace/name.
- `squashfs_xattr_handler_get()` adapts to VFS xattr handlers.
- Handler objects define user, trusted, and security prefixes and flags.
- `squashfs_xattr_handlers` is installed into `sb->s_xattr`.

## Control Flow
List starts from the inode's xattr metadata pointer, reads each entry, finds the namespace handler, optionally copies the visible prefixed name into the user buffer, then skips value data. Get scans entries until namespace and name match; for out-of-line values it follows the stored xattr pointer, then reads the value size and value bytes or returns the size.

## Dependencies
Depends on metadata reads, xattr VFS helpers/constants, capability check for trusted listing, private inode xattr fields, and `msblk->xattr_table`/`xattr_id_table` initialized at mount.

## Integration Points
`inode.c`, `namei.c`, and `symlink.c` expose listxattr through inode ops. `super.c` installs the handler array and `xattr_id.c` resolves inode xattr ids to metadata pointers.

## Risks
Malformed xattr sizes or out-of-line pointers can produce metadata read errors. Listing uses privilege filtering for trusted attributes. Buffer-size handling must return `-ERANGE` when the caller buffer is too small. Unknown xattr types are ignored rather than fatal in list handling.

## Test/Build Signals
Build only when `CONFIG_SQUASHFS_XATTR` is enabled. Runtime tests should cover `listxattr`, `getxattr`, trusted visibility with/without capability, out-of-line values, small buffers, and images with xattrs disabled or unsupported.
