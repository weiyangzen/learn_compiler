# Research: sources/linux/fs/ext4/truncate.h

## Purpose

`truncate.h` provides small inline helpers shared by ext4 truncate-related code. It handles cleanup after failed writes and computes journal transaction credit needs for truncate operations.

## Important APIs/Data Structures

- `ext4_truncate_failed_write(struct inode *inode)` invalidates pagecache past the current inode size and calls `ext4_truncate()` for blocks allocated by a failed write that never became visible to userspace.
- `ext4_blocks_for_truncate(struct inode *inode)` estimates the journal transaction size needed for the next truncate chunk.
- Key data structures are `struct inode`, `struct address_space`, `inode->i_mapping`, `inode->i_size`, `inode->i_blocks`, and the superblock block-size fields.
- Important ext4 types/macros include `ext4_lblk_t`, `EXT4_MAX_TRANS_DATA`, and `EXT4_DATA_TRANS_BLOCKS()`.

## Control Flow

Failed write cleanup enters `ext4_truncate_failed_write()`. It takes the mapping invalidate lock, truncates inode pages to `inode->i_size`, calls `ext4_truncate(inode)` to release blocks beyond the visible size, and releases the invalidate lock. It intentionally skips `ext4_break_layouts()` because the blocks being discarded were never visible to userspace.

Transaction sizing enters `ext4_blocks_for_truncate()`. It derives a rough block count from `inode->i_blocks`, normalizes very small or corrupt-looking values to at least 2, caps the value at `EXT4_MAX_TRANS_DATA`, and adds the base data transaction block count for the superblock.

## Dependencies

The helpers depend on Linux pagecache invalidation and truncate APIs plus ext4's truncate implementation and journaling credit macros. This header assumes the including translation unit has already included the relevant inode, mapping, and ext4 definitions.

## Integration Points

- Write paths include this helper after failed writes that may have allocated blocks beyond `i_size`.
- Truncate/delete paths use `ext4_blocks_for_truncate()` to bound journal transactions while freeing file blocks.
- `ext4_truncate()` is the core ext4 block-release operation invoked by failed-write cleanup.
- Pagecache and buffer invalidation integrate through `filemap_invalidate_lock()`, `truncate_inode_pages()`, and `filemap_invalidate_unlock()`.

## Risks

- Lock ordering matters: the helper takes the mapping invalidate lock around pagecache truncation and ext4 block truncation. Calling it from a context already holding incompatible locks could deadlock.
- The journal credit estimate is deliberately defensive against corrupt `i_blocks`, but it is still an estimate. Too few credits can force retry/extend behavior elsewhere; too many can waste journal capacity.
- Failed-write cleanup assumes discarded blocks were never user-visible. Reusing it for visible truncation would bypass layout breaking and could violate DAX or lease/layout expectations.
- `inode->i_blocks` is sector-based, so block-size shift arithmetic must remain correct across supported filesystem block sizes.

## Test/Build Signals

- Build coverage is mostly compile-time because this header provides inline helpers included by truncate/write code.
- Tests should cover failed buffered writes that allocate blocks and then shrink back to `i_size`, including pagecache invalidation and block freeing.
- Corrupt or unusual `i_blocks` values should exercise the minimum and maximum transaction credit clamps.
- Filesystem block sizes should be varied to verify `i_blocks` to filesystem-block conversion.
