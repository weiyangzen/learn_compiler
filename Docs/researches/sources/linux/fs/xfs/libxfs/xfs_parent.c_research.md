# Research: sources/linux/fs/xfs/libxfs/xfs_parent.c

## Purpose
Implements parent pointer attribute validation, hashing, lookup, creation, removal, replacement, extraction, and specialized repair set/unset operations.

## Important APIs and Data Structures
Exports `xfs_parent_namecheck`, `xfs_parent_valuecheck`, `xfs_parent_hashval`, `xfs_parent_hashattr`, `xfs_parent_addname`, `xfs_parent_removename`, `xfs_parent_replacename`, `xfs_parent_from_attr`, `xfs_parent_lookup`, `xfs_parent_set`, and `xfs_parent_unset`. Uses `struct xfs_parent_rec`, `struct xfs_parent_args`, `struct xfs_da_args`, `struct xfs_name`, and `xfs_parent_args_cache`.

## Control Flow
Validation rejects incomplete parent attrs, invalid dirent-style names, missing parent feature support, wrong value length, null values, and invalid parent directory inode numbers. Hashing combines the dirent name hash with the parent inode number to reduce hardlink collisions. Add, remove, and replace operations ensure the child attr fork exists and extents are readable, initialize attr args with parent filter and logged operation flags, fill old and new parent records, and call the attr set/remove/replace helpers. Extraction validates a raw parent xattr and copies parent inode and generation out. Repair helpers validate inputs, prepare scratch args without a transaction, and perform immediate attr create or remove.

## Dependencies
Depends on directory name validation and hashing, attr fork and attr update APIs, transaction/defer infrastructure, XFS feature predicates, inode health marking, tracepoints, and parent pointer log item support through attr operations.

## Integration Points
Directory create, unlink, and rename paths call add/remove/replace to keep parent pointers synchronized with dirents. Metadir creation uses parent-pointer update context. Scrub and repair can query or directly set/unset parent pointers through the repair APIs.

## Risks
A missing or failed parent pointer update can make directory topology inconsistent. Parent pointers require an attr fork; absence is treated as corruption. The value must remain local and exactly `struct xfs_parent_rec` sized. Hash changes would affect attr lookup behavior and repair expectations.

## Test and Build Signals
Build coverage requires attr, dir, transaction, and parent-pointer feature code. Runtime signals include creating, unlinking, and renaming files on parent-enabled filesystems, hardlink cases with identical names in different parents, attr validation rejecting malformed parent pointers, and repair set/unset behavior.
