# Research: sources/linux/fs/minix/itree_v1.c

## Purpose

This file specializes the generic Minix indirect-tree implementation for original Minix V1 inodes. V1 uses 16-bit block pointers, seven direct data pointers, one single-indirect pointer, and one double-indirect pointer.

## Important APIs and Data Structures

- `enum { DEPTH = 3, DIRECT = 7 }` configures the generic code for direct, single-indirect, and double-indirect addressing.
- `typedef u16 block_t` defines V1 block pointers as host-order 16-bit values.
- `i_data()` returns the V1 zone-pointer array `minix_i(inode)->u.i1_data`.
- `block_to_path()` translates a logical block number into offsets consumed by `itree_common.c`.
- `V1_minix_get_block()`, `V1_minix_truncate()`, and `V1_minix_blocks()` expose the specialized common-code routines to `inode.c`.

## Control Flow

`block_to_path()` rejects negative blocks and blocks beyond `i_sb->s_maxbytes`. Blocks 0 through 6 map directly into inode zone entries. Blocks after that use inode entry 7 as the single-indirect root with up to 512 entries. Remaining supported blocks use inode entry 8 as the double-indirect root, with the next offset selecting a single-indirect block and the final offset selecting a data block.

After defining the V1 geometry, the file includes `itree_common.c`. The exported wrapper functions call the generated static `get_block()`, `truncate()`, and `nblocks()` implementations specialized for `u16` pointers and `DEPTH == 3`.

## Dependencies

This file depends on `minix.h`, buffer-head APIs, and slab declarations. It is tightly coupled to the V1 raw inode layout handled in `inode.c`, which copies nine on-disk zone pointers into `u.i1_data`.

## Integration Points

- `inode.c` dispatches to `V1_minix_get_block()` for V1 buffered reads, writes, bmap, and writepage paths.
- `minix_truncate()` dispatches to `V1_minix_truncate()` for regular files, directories, and symlinks on V1 filesystems.
- `minix_getattr()` uses `V1_minix_blocks()` to report block usage.
- The superblock validator in `inode.c` enforces a V1 max-size limit compatible with this two-level tree.

## Risks

- V1 uses 16-bit block numbers; images larger than addressable block ranges or incorrect max-size checks can wrap block references.
- `block_to_path()` uses fixed `512` fanout, which assumes the V1 Minix block size used by this filesystem implementation.
- The V1 inode has fewer effective block pointers than the in-memory union can hold, so readers and writers must continue copying exactly nine V1 zone entries.
- Boundary tests around direct block 6, first indirect block, and first double-indirect block are especially sensitive.

## Test and Build Signals

- Build confirms `itree_common.c` compiles with `block_t == u16` and `DEPTH == 3`.
- Test files should cover logical blocks 0, 6, 7, 518, and the final allowed V1 block.
- Truncate tests should remove data from direct-only files, single-indirect files, and double-indirect files, followed by bitmap consistency checks.
- `stat` block counts should change as indirect metadata blocks are added and removed.
