# Research: sources/linux/fs/xfs/libxfs/xfs_attr.h

## Purpose

This header defines the core public contracts for XFS extended attribute operations. It describes attribute storage formats, list cursor state, delayed operation state, attr update modes, and helper functions used by the implementation files.

## Important APIs/Data Structures

- `ATTR_MAX_VALUELEN` sets the maximum attribute value or attr list buffer size to 64 KiB.
- `struct xfs_attrlist_cursor_kern` tracks hash, block, duplicate offset, and initialization state for list iteration.
- `struct xfs_attr_list_context` carries transaction, inode, cursor, output buffer, namespace filter, list callback, and iteration stop/error state for attr list operations.
- `enum xfs_delattr_state` enumerates delayed attr states for shortform, leaf, node, remote allocation, replace, old-attr removal, and completion.
- `struct xfs_attr_intent` stores delayed attr work: da state, args, shared logged name/value storage, operation flags, current state, and remote allocation cursor/map data.
- `enum xfs_attr_update` identifies remove, upsert, create-only, and replace-only update semantics.
- Inline helpers `xfs_attr_is_shortform`, `xfs_attr_init_add_state`, `xfs_attr_init_remove_state`, and `xfs_attr_init_replace_state` select initial delayed operation states from the current attr fork format and logging mode.
- `xfs_attr_sethash` computes and stores the namespace-sensitive attr hash in `xfs_da_args`.

## Control Flow

The header's diagrams document the delayed remove and set state machines. Remove starts by locating the attr, marking remote attrs incomplete, invalidating/removing remote value blocks if present, removing the leaf entry, fixing hashes, and optionally shrinking the tree. Set starts by adding an attr fork if needed, trying shortform, converting to leaf if shortform is too small, trying leaf insertion, converting/splitting to node when needed, allocating remote blocks, writing remote values, and completing replace cleanup if necessary.

The inline initial-state helpers encode the state machine entry selection. Add operations mark `XFS_DA_OP_ADDNAME` and begin in shortform, leaf, or node add state. Remove operations begin in the corresponding remove state. Replace operations mark both add and replace flags; logged replace operations remove first so recovery can rebuild from logged name/value data, while unlogged replace operations add first and then atomically flip incomplete flags.

## Dependencies

This header forward-declares XFS inode, transaction, da args, attr list, and attr intent logging types. It uses constants and types from included XFS format/log headers through consumers, including namespace bits such as `XFS_ATTR_ROOT`, `XFS_ATTR_SECURE`, `XFS_ATTR_PARENT`, and intent operation flags such as `XFS_ATTRI_OP_FLAGS_*`.

## Integration Points

The declarations connect attr implementation files with attr item logging, transaction code, inode attr fork manipulation, list callers, and xattr/front-end update code. `xfs_attr_intent_cache` exposes the slab cache used by delayed operation infrastructure. The exported helpers allow code outside `xfs_attr.c` to calculate reservation sizes, add attr forks, and enqueue or iterate attr operations.

## Risks

Several state enum values are intentionally ordered: replace setup relies on add/remove states for a format being sequential, and node remote states mirror leaf remote states. Reordering without updating state transitions would break delayed operations. The list context stores error/stop state in `seen_enough`, so callers must treat it as more than a boolean. The initial-state helpers assume the attr fork state has already been made readable enough for `xfs_attr_is_leaf` where required.

## Test/Build Signals

Compile-time coverage should catch declaration drift between this header and implementation files. Strong runtime signals are xfstests that exercise all `enum xfs_attr_update` modes, logged and unlogged replace, delayed attr recovery, list cursor resume, parent pointer attributes, and format transitions across shortform, leaf, node, and remote-value attrs.
