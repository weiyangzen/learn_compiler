# Research: sources/linux/include/linux/dqblk_qtree.h

## Purpose
This header defines shared support structures and operations for quota file formats that store quota records in a tree.

## Important APIs/data structures
- `QTREE_INIT_ALLOC`, `QTREE_INIT_REWRITE`, `QTREE_DEL_ALLOC`, and `QTREE_DEL_REWRITE` describe worst-case block allocation/rewrite needs.
- `struct qtree_fmt_operations` lets a quota format convert quota records between memory and disk and test whether a disk record belongs to a dquot ID.
- `struct qtree_mem_dqinfo` stores quota-file state: superblock, quota type, block counts, free lists, block-size geometry, entry size, tree depth, and format operations.
- APIs include `qtree_write_dquot()`, `qtree_read_dquot()`, `qtree_delete_dquot()`, `qtree_release_dquot()`, `qtree_entry_unused()`, `qtree_depth()`, and `qtree_get_next_id()`.

## Control flow
Quota code initializes `qtree_mem_dqinfo` with file geometry and format callbacks, computes tree depth with `qtree_depth()`, then uses qtree operations to read, write, delete, release, or iterate quota entries. The qtree core delegates disk serialization and ID matching to `qtree_fmt_operations`.

## Dependencies
The header depends on Linux integer types and forward declarations of `struct dquot` and `struct kqid`; it also references `struct super_block` through `qtree_mem_dqinfo`.

## Integration points
It is shared by quota format implementations, including the v2 quota wrapper in `dqblk_v2.h`. Filesystem quota code integrates through `struct dquot` and superblock-specific quota state.

## Risks
Tree geometry depends on `dqi_usable_bs` and entry size being correct; wrong values can produce bad depth or block indexing. Format callbacks are trusted to serialize and identify entries correctly. The depth helper multiplies entries until covering 32-bit IDs, so invalid block geometry can distort traversal.

## Test/build signals
Build coverage comes from quota format code. Runtime signals include successful quota read/write/delete cycles, correct iteration by `qtree_get_next_id()`, and no quota-file corruption under allocation/rewrite-heavy updates.
