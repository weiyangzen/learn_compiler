# Research: sources/linux/fs/xfs/libxfs/xfs_parent.h

## Purpose
Declares parent pointer validators, hash helpers, record initialization helpers, update context allocation, directory-operation update APIs, raw extraction, and repair interfaces.

## Important APIs and Data Structures
Defines inline `xfs_parent_rec_init`, `xfs_inode_to_parent_rec`, `xfs_parent_start`, and `xfs_parent_finish`. Declares `struct xfs_parent_args` with old record, new record, and `struct xfs_da_args`. Declares add, remove, replace, lookup, set, unset, hash, and validation functions.

## Control Flow
Inline record helpers store inode number and generation in big-endian parent records. `xfs_parent_start` returns no context when the parent feature is disabled, otherwise allocates a zeroed context from `xfs_parent_args_cache`. `xfs_parent_finish` frees the context if one was allocated.

## Dependencies
Depends on parent feature predicates, inode generation access, XFS attr argument structures, mount and inode types, and the parent args kmem cache.

## Integration Points
Included by directory operation code, metadir code, repair code, and attr validation paths. The start/finish helpers let callers remain feature-agnostic while preparing parent pointer updates.

## Risks
Callers must not dereference a null parent args pointer when the feature is disabled. The comment for parent record helpers says "attribute name" though the record is used as the value in this implementation, so users should follow the code contract rather than the wording.

## Test and Build Signals
Build signals include all parent-pointer users matching the declared API. Runtime coverage includes feature-disabled no-op allocation, feature-enabled allocation/free, and parent record creation during dirent add/remove/rename.
