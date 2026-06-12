# Research: sources/linux/fs/quota/quota_tree.h

## Purpose
`quota_tree.h` defines the shared on-disk data-block header and root-block offset for the v2 quota trie implementation. It is the small contract between `quota_tree.c` and format users.

## Important APIs/data structures
The key structure is `struct qt_disk_dqdbheader`, a little-endian, padded header with `dqdh_next_free`, `dqdh_prev_free`, and `dqdh_entries`. `QT_TREEOFF` is defined as block `1`, meaning the trie root begins after the file header and info block.

## Control flow
The header does not implement control flow directly. `quota_tree.c` reads this header at the start of each quota data block to validate free-list links, count valid entries, decide whether a data block is full or empty, and move blocks between the free-entry and free-block lists.

## Dependencies
It depends on `linux/types.h` for fixed-width little-endian types and `linux/quota.h` for quota context. The packed layout is intentionally plain C struct layout with padding fields to produce the expected quota-block entry geometry.

## Integration points
`quota_tree.c` includes this header for tree operations; `quota_v2.c` indirectly depends on it when using the generic tree support for v2r0 and v2r1 disk dquot formats.

## Risks
Changing this structure is an on-disk format change. Field size, endianness, padding, and `QT_TREEOFF` are assumed by existing quota files. The comment about fitting entries in a block reflects layout-sensitive arithmetic in `qtree_dqstr_in_blk`.

## Test/build signals
Build signals are inclusion by `quota_tree.c` and v2 quota support. Runtime validation comes indirectly through mounting v2 quota files, traversing tree data blocks, and corruption tests that exercise `dqdh_next_free`, `dqdh_prev_free`, and `dqdh_entries` range checks.
