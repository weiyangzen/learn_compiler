# Research: sources/linux/fs/xfs/xfs_attr_list.c

## Purpose
`xfs_attr_list.c` implements attribute listing for XFS across shortform, leaf, and node-format attr forks, including cursor-based continuation and corruption checking.

## Important APIs/Data Structures
- `xfs_attr_list_context` drives listing through the inode, transaction, cursor, output callback, buffer size, and state flags.
- `xfs_attr_shortform_list` lists inline attr fork entries, sorting by hash when the caller's buffer cannot hold all entries.
- `xfs_attr_node_list_lookup` descends the attr btree to find the cursor hash target.
- `xfs_attr_node_list` iterates leaf blocks in hash order from a node-format fork.
- `xfs_attr3_leaf_list_int` copies entries from one attr leaf block.
- `xfs_attr_list_ilocked` dispatches by attr fork format with the inode already locked.
- `xfs_attr_list` is the public lock-taking entry point.

## Control Flow
Shortform listing either streams entries directly when they all fit or builds a sorted temporary array keyed by attr hash and original entry number, then resumes from the cursor. Node listing validates the cursor block if provided, falls back to root descent by hash when invalid, then scans linked leaves until the output buffer is full or the leaf chain ends. Leaf listing resynchronizes duplicate hash offsets when necessary, decodes local or remote value metadata, checks names and namespaces, and emits entries through `context->put_listent`. The top-level function rejects shutdown, takes shared attr map locking, dispatches, and unlocks.

## Dependencies
The file depends on XFS attr shortform and leaf formats, da btree node readers and verifiers, attr hash/name/namespace helpers, transaction buffer release, corruption reporting, tracepoints, and dirattr health marking.

## Integration Points
It is used by XFS xattr/listxattr style paths and any internal attr enumeration. The callback-based output model lets callers either fill a user buffer or search by scanning entries.

## Risks
Cursor validation is subtle: stale or malicious cursor state must not cause wrong block traversal. Shortform parsing must bounds-check entries against `if_bytes`. Duplicate hash handling must resume at the right offset. The code intentionally ignores incomplete entries unless requested, so callers must select `allow_incomplete` correctly.

## Test/Build Signals
Tests should list shortform attrs that fit and do not fit, repeated calls with cursors, duplicate hash values, local and remote leaf attrs, node-format attrs across multiple leaves, incomplete entries, and corrupted headers/namespaces. Shutdown should return `-EIO`.
