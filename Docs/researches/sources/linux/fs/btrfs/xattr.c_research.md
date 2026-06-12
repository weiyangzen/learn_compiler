# Research: sources/linux/fs/btrfs/xattr.c

## Purpose
`xattr.c` implements Btrfs extended-attribute storage and VFS xattr handlers. It reads, writes, removes, lists, validates, and initializes xattrs stored as Btrfs xattr dir items, including security labels, POSIX-related security attributes, user/trusted attributes, and Btrfs property xattrs.

## Important APIs/Data Structures
- `btrfs_getxattr()` looks up a `BTRFS_XATTR_ITEM_KEY` dir item and copies its value into the caller buffer or returns the value length for size probes.
- `btrfs_setxattr()` performs insert, replace, or delete inside an existing transaction and updates inode runtime flags on success.
- `btrfs_setxattr_trans()` starts or reuses a transaction, calls `btrfs_setxattr()`, updates inode version/ctime, and writes the inode item.
- `btrfs_listxattr()` iterates all xattr items for an inode and returns NUL-terminated xattr names or the required list size.
- VFS handler callbacks wrap generic prefixes through `xattr_full_name()` and dispatch to generic, security-specific, or Btrfs-property-specific set/get paths.
- `btrfs_xattr_handlers[]` registers handlers for `security.`, `trusted.`, `user.`, and `btrfs.` namespaces.
- `btrfs_initxattrs()` and `btrfs_xattr_security_init()` bridge Linux security initialization into Btrfs transaction-backed xattr creation.

## Control Flow
The get path allocates a path, calls `btrfs_lookup_xattr()` for the inode number/name, validates the caller buffer size, then reads the value from the packed dir item layout `dir_item | name | data`.

The set path first enforces `BTRFS_MAX_XATTR_SIZE`. A `NULL` value is removal: lookup under the transaction, optionally require existence for `XATTR_REPLACE`, then delete the dir item. For replacement, the function first does a read-only lookup to enforce existence, then inserts or finds the existing packed item. If an existing item is present, it preserves atomic replace semantics by either extending/truncating the item in place or deleting the old packed entry before extending the item for the new value. Successful mutations mark the inode for full copy and clear the no-xattrs runtime flag.

`btrfs_setxattr_trans()` starts a two-unit transaction unless one is already present in `current->journal_info`, which is expected for security xattr setup during inode creation. After setting the xattr, it updates inode version and ctime and persists the inode, aborting the transaction on inode-update failure.

The list path walks xattr keys from offset zero, stops once object id or key type moves past the target inode xattrs, and iterates each packed dir item within a leaf item.

VFS handler set callbacks reject readonly roots. Security handlers cache absence of `security.capability` with `BTRFS_INODE_NO_CAP_XATTR` and clear the cache when setting capabilities. The `btrfs.` namespace validates and applies properties through property helpers rather than the generic xattr setter.

## Dependencies
The file depends on Linux fs, slab, xattr, security, POSIX ACL xattr, inode-version, and memory-allocation context APIs. Local dependencies include Btrfs tree/path access, inode wrappers, transactions, disk/inode updates, property validation, locking assertions, accessors, and dir-item lookup/insert/delete helpers.

## Integration Points
- VFS xattr operations enter through `btrfs_xattr_handlers[]`, `btrfs_getxattr()`, `btrfs_setxattr_trans()`, and `btrfs_listxattr()`.
- Security subsystem initialization calls `btrfs_xattr_security_init()`, which uses `security_inode_init_security()` with the active transaction.
- Btrfs property handling for `btrfs.*` attributes integrates with `btrfs_validate_prop()`, `btrfs_ignore_prop()`, and `btrfs_set_prop()`.
- Tree storage is shared with dir-item helpers: `btrfs_lookup_xattr()`, `btrfs_insert_xattr_item()`, `btrfs_match_dir_item_name()`, and `btrfs_delete_one_dir_name()`.
- Inode metadata consistency depends on transaction helpers and `btrfs_update_inode()`.

## Risks
- Packed xattr dir items require careful pointer arithmetic; wrong `name_len`, `data_len`, or item-size handling can corrupt adjacent xattrs in the same item.
- Atomic replace semantics are important for ACL/security readers; deleting before the replacement is safely inserted can make attributes temporarily disappear.
- The nested transaction reuse path relies on `current->journal_info` being a valid Btrfs transaction with space already reserved for security xattr setup.
- `security.capability` negative caching must be cleared whenever capabilities are set or initialized, or future lookups can falsely return `-ENODATA`.
- `btrfs_listxattr()` must maintain `total_size` even during size-probe mode and must detect `-ERANGE` before writing past the caller buffer.
- Property xattrs bypass generic xattr mutation and must stay aligned with property validation semantics.

## Test/Build Signals
- Build signals include handler callback signatures matching the kernel xattr API and prototypes in `xattr.h`.
- Functional tests should cover get size probes, small-buffer `-ERANGE`, missing xattr `-ENODATA`, create existing `-EEXIST`, replace missing `-ENODATA`, removal, packed multiple-xattr replacement, and list buffer sizing.
- Security tests should cover `security.capability` lookup caching, security initialization during inode creation with an existing transaction, and readonly-root rejection.
- Property tests should cover validation failures, ignored properties, successful property set, inode ctime/version updates, and transaction abort on inode update failure.
