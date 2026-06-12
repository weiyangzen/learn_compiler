# Research: sources/linux/fs/erofs/xattr.c

## Purpose

This file implements EROFS extended attribute lookup, listing, long-prefix initialization, POSIX ACL retrieval, and optional inode-sharing fingerprints. It reads both inline xattrs stored beside each inode and shared xattr entries stored in the filesystem-wide xattr area, while honoring mount options and capability checks for user/trusted/security namespaces.

## Important APIs/Data Structures

- `struct erofs_xattr_iter` carries xattr traversal state: target superblock, metadata buffer, on-disk position, output buffer, lookup name/index, and listxattr dentry.
- `erofs_init_inode_xattrs()` lazily initializes per-inode xattr metadata including `xattr_name_filter`, `xattr_shared_count`, and `xattr_shared_xattrs`.
- `erofs_getxattr()` is the internal lookup engine used by xattr handlers, POSIX ACLs, and inode fingerprinting.
- `erofs_listxattr()` is the VFS-facing list implementation exported through `xattr.h`.
- `erofs_xattr_handlers[]` registers user, trusted, and optional security xattr handlers.
- `erofs_xattr_prefixes_init()` loads long xattr prefix metadata from plain metadata, packed inode data, or metabox metadata.
- `erofs_get_acl()`, `erofs_inode_has_noacl()`, and `erofs_xattr_fill_inode_fingerprint()` provide optional POSIX ACL and page-cache sharing support.

## Control Flow

- Every lookup or listing first calls `erofs_init_inode_xattrs()`. This function uses inode flag bits and `wait_on_bit_lock()` to ensure one initializer reads the ibody header and shared xattr ids, then publishes results with a memory barrier before setting `EROFS_I_EA_INITED_BIT`.
- Inline iteration starts at `erofs_iloc(inode) + inode_isize + xattr_header_size`, reads each `erofs_xattr_entry`, validates entry size against `xattr_isize`, and dispatches to get or list callbacks.
- Shared iteration walks `vi->xattr_shared_xattrs[]`, converts each id to an offset under `sbi->xattr_blkaddr`, and applies the same per-entry callbacks.
- `erofs_getxattr_foreach()` matches namespace index, long-prefix infix, and name bytes, then either reports required value size or copies value bytes into the caller buffer.
- `erofs_listxattr_foreach()` expands base prefixes plus optional long-prefix infixes, applies namespace list permissions, and emits NUL-terminated xattr names.
- Long-prefix setup reads a sequence of length-prefixed metadata blobs and, for inode sharing, NUL-terminates the configured fingerprint infix.
- POSIX ACL lookup maps ACL type to EROFS xattr index, fetches the value, and converts it with `posix_acl_from_xattr()`.

## Dependencies

- EROFS metadata buffer helpers: `erofs_read_metabuf()`, `erofs_bread()`, `erofs_init_metabuf()`, `erofs_put_metabuf()`, `erofs_read_metadata()`, `erofs_iloc()`, and block offset helpers.
- VFS xattr and ACL infrastructure: `struct xattr_handler`, namespace prefixes, `xattr_handler_can_list()`, `posix_acl_from_xattr()`, and capability checks.
- `xxhash` provides the optional on-disk xattr name filter fast-negative path.
- Superblock feature flags control xattr filter use, long-prefix format, shared xattrs in metabox, plain prefix storage, POSIX ACL support, security xattrs, and inode sharing.

## Integration Points

- `super.c` installs `erofs_xattr_handlers` into `sb->s_xattr`, calls prefix initialization after root creation, and cleans prefixes during `put_super`.
- Inode initialization elsewhere supplies `vi->xattr_isize`, `inode_isize`, `nid`, and metabox state consumed here.
- `erofs_get_acl()` integrates with inode operations that need POSIX ACLs.
- `erofs_inode_has_noacl()` provides a fast path for inode setup by using the on-disk xattr name filter to avoid ACL fetches.
- `erofs_xattr_fill_inode_fingerprint()` feeds page-cache sharing by constructing an opaque fingerprint from an xattr value and optional domain id.

## Risks

- On-disk xattr sizes and shared counts are corruption-sensitive. The file checks for unsupported empty headers, undersized headers, shared id array overflow, entry sizes past `xattr_isize`, and invalid long-prefix references.
- Lazy initialization relies on memory barriers around `EROFS_I_EA_INITED_BIT`; changing publication order can expose partially initialized shared xattr arrays.
- Long-prefix matching combines infix and entry names. Off-by-one errors could cause false matches, missing xattrs, or invalid list output.
- The xattr name filter is a negative filter only when the reserved field is zero; treating it as authoritative under other formats would hide real xattrs.
- POSIX ACL and inode-sharing callers depend on exact xattr sizes and should treat zero, negative, or block-size-exceeding values as invalid.

## Test/Build Signals

- Build signal: compile with `CONFIG_EROFS_FS_XATTR`, `CONFIG_EROFS_FS_POSIX_ACL`, `CONFIG_EROFS_FS_SECURITY`, and `CONFIG_EROFS_FS_PAGE_CACHE_SHARE` both enabled and disabled where practical.
- Functional signal: `getxattr`, `listxattr`, `trusted.*`, `security.*`, and ACL retrieval should work for inline-only, shared-only, and mixed xattr images.
- Corruption tests should cover bogus `xattr_isize`, excessive shared count, invalid long-prefix index, malformed prefix lengths, and entries that exceed the inode xattr area.
- Concurrency signal: parallel xattr reads on the same inode should initialize once and produce stable results without leaking `xattr_shared_xattrs`.
