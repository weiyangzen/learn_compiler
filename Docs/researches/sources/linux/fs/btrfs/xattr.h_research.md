# Research: sources/linux/fs/btrfs/xattr.h

## Purpose
`xattr.h` declares the Btrfs extended-attribute interface used by VFS handlers, inode creation/security initialization, and internal transaction-backed xattr updates.

## Important APIs/Data Structures
- `btrfs_xattr_handlers[]` exposes the namespace handler table consumed by inode/superblock setup.
- `btrfs_getxattr()` retrieves a named xattr from an inode.
- `btrfs_setxattr()` mutates an xattr under a caller-supplied `btrfs_trans_handle`.
- `btrfs_setxattr_trans()` wraps xattr mutation with transaction creation/reuse and inode metadata update.
- `btrfs_listxattr()` lists all xattr names attached to a dentry inode.
- `btrfs_xattr_security_init()` initializes security xattrs for a new inode under an existing transaction.
- Forward declarations keep the header narrow: it only needs `dentry`, `inode`, `qstr`, `xattr_handler`, and `btrfs_trans_handle`.

## Control Flow
Callers that already own a transaction use `btrfs_setxattr()` directly. VFS-style callers use `btrfs_setxattr_trans()` so the implementation can reserve transaction space, set the xattr, update inode version/ctime, and end the transaction when appropriate.

Security initialization passes the active transaction, new inode, parent directory, and name into `btrfs_xattr_security_init()`, which delegates to the security subsystem and writes any returned security xattrs through the implementation in `xattr.c`.

## Dependencies
The header includes only Linux integer type definitions and relies on forward declarations for VFS and Btrfs transaction types. The implementation behind these declarations depends on tree item, transaction, inode, property, and security APIs, but the header avoids exposing those details.

## Integration Points
- Filesystem inode and superblock setup use `btrfs_xattr_handlers[]` to register supported xattr namespaces.
- Inode creation paths call `btrfs_xattr_security_init()` while holding a transaction.
- Internal Btrfs code can call the transaction-aware setter when it already has reservation context.
- VFS xattr list/get/set paths use the public declarations here and the handler table implemented in `xattr.c`.

## Risks
- `btrfs_setxattr()` asserts that the transaction argument is non-NULL; callers without a transaction must use `btrfs_setxattr_trans()`.
- The distinction between `value == NULL` for removal and an empty string/value for a zero-length attribute is implemented in `xattr.c`; callers must pass the intended pointer/size combination.
- Handler-table order and prefixes live in the implementation, so changes to namespace support must keep this declaration and users synchronized.

## Test/Build Signals
- Compile coverage should ensure all declarations match `xattr.c` definitions and kernel xattr handler signatures.
- Link coverage should confirm `btrfs_xattr_handlers[]` is exported exactly once by the implementation.
- Behavioral coverage comes from xattr get/set/list/security-init tests that include both transaction-owned and transaction-wrapping call paths.
