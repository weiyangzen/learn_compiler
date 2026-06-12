# Research: sources/linux/fs/minix/itree_v2.c

## Purpose

This file specializes the generic Minix indirect-tree implementation for Minix V2 and V3 style inodes. It uses 32-bit block pointers and supports direct, single-indirect, double-indirect, and triple-indirect addressing.

## Important APIs and Data Structures

- `enum { DIRECT = 7, DEPTH = 4 }` enables one more level than V1.
- `typedef u32 block_t` defines V2/V3 block pointers as host-order 32-bit values.
- `i_data()` returns `minix_i(inode)->u.i2_data`, matching the V2 raw inode zone-pointer layout.
- `DIRCOUNT` and `INDIRCOUNT(sb)` express direct pointer count and per-indirect-block fanout based on block size and 32-bit entries.
- `V2_minix_get_block()`, `V2_minix_truncate()`, and `V2_minix_blocks()` expose the specialized common-code routines.

## Control Flow

`block_to_path()` rejects negative logical blocks and logical offsets beyond `s_maxbytes`. Blocks below `DIRCOUNT` use inode direct pointers. The next `INDIRCOUNT(sb)` blocks use inode entry 7 as the single-indirect root. The next squared fanout range uses inode entry 8 as the double-indirect root. Remaining supported blocks use inode entry 9 as the triple-indirect root, deriving three offsets from division and modulo by `INDIRCOUNT(sb)`.

The file then includes `itree_common.c`, causing the common mapper, allocator, truncator, and block-count estimator to be compiled with V2/V3 geometry. The wrappers are called by `inode.c` for both Minix V2 and Minix V3 because V3 uses the same 32-bit zone pointer model.

## Dependencies

This file depends on `minix.h` and buffer-head APIs. Its behavior depends on `sb->s_blocksize_bits`, which may differ for V3 because `inode.c` can set the block size from the V3 superblock. It assumes the raw inode import/export paths copy ten zone entries for V2/V3.

## Integration Points

- `inode.c` uses these wrappers whenever `INODE_VERSION(inode) != MINIX_V1`.
- `minix_fill_super()` selects V2 for Minix2 magic values and V3 for Minix3 magic values; both route here for block mapping.
- Buffered I/O, bmap, writeback, symlink storage, and truncate all reach this file through `minix_get_block()` or `minix_truncate()`.

## Risks

- `INDIRCOUNT(sb) * INDIRCOUNT(sb)` is evaluated in integer arithmetic; very large fanout assumptions should be checked against supported block sizes.
- Triple-indirect offset math must remain consistent with the number of inode zone entries copied by the V2 inode reader/writer.
- V3 block-size variability increases boundary-test requirements compared with fixed V1 geometry.
- Incorrect `s_maxbytes` or block-size setup can let `block_to_path()` compute offsets for unrepresentable logical blocks.

## Test and Build Signals

- Build confirms `itree_common.c` compiles with `block_t == u32` and `DEPTH == 4`.
- Tests should create V2 and V3 files crossing direct, single-indirect, double-indirect, and triple-indirect thresholds.
- V3 tests should include the supported block sizes provided by valid Minix3 superblocks.
- Truncation and ENOSPC tests should verify that indirect metadata blocks are freed and counted correctly.
