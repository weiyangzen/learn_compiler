# Research: sources/linux/fs/jffs2/security.c

## Purpose
`security.c` integrates JFFS2 with Linux security xattrs. It initializes LSM-provided security labels on new inodes and exposes the `security.*` xattr handler.

## Important APIs And Data Structures
- `jffs2_init_security()` calls `security_inode_init_security()` for new inode labeling.
- `jffs2_initxattrs()` iterates an LSM-provided `struct xattr` array and stores each label with `do_jffs2_setxattr()`.
- `jffs2_security_getxattr()` and `jffs2_security_setxattr()` bridge VFS xattr operations to JFFS2 xattr storage using `JFFS2_XPREFIX_SECURITY`.
- `jffs2_security_xattr_handler` registers the `XATTR_SECURITY_PREFIX` handler.

## Control Flow
During inode creation, `jffs2_init_security()` asks the Linux security layer to compute labels. The callback `jffs2_initxattrs()` writes each returned name/value pair into JFFS2 xattr storage and stops on the first error.

For ordinary `security.*` get/set operations, the xattr handler functions pass the suffix name, buffer, size, and flags into the common JFFS2 xattr helpers with the security prefix selector.

## Dependencies
- Includes Linux xattr and security headers.
- Depends on `do_jffs2_getxattr()` and `do_jffs2_setxattr()` declared through `nodelist.h` / xattr integration.
- Depends on `JFFS2_XPREFIX_SECURITY` and `XATTR_SECURITY_PREFIX`.

## Integration Points
- Called from `jffs2_do_create()` in `write.c` after the initial inode metadata node is written.
- The exported handler is included in the filesystem xattr handler table assigned by `super.c`.
- Shares storage and on-flash behavior with the xattr scan/read/write paths referenced by `scan.c`, `summary.c`, and `readinode.c`.

## Risks
- Security label initialization happens after the new inode node is written; failures return an error after some on-flash state already exists.
- The callback writes multiple labels sequentially and does not roll back labels already written if a later one fails.
- Correct behavior depends on the common xattr layer enforcing namespace permissions and size limits.

## Test And Build Signals
- Build requires security and xattr support headers and the JFFS2 xattr implementation.
- Tests should create files under LSMs that provide labels, read/write `security.*` xattrs, and verify failure propagation from `do_jffs2_setxattr()`.
- Runtime signals are mostly xattr helper return codes; this file does not add its own warning paths.
