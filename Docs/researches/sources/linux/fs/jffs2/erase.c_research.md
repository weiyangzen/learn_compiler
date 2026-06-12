# Research: sources/linux/fs/jffs2/erase.c

## Purpose
Manages physical eraseblock erasure, post-erase verification, cleanmarker writing, bad-block handling, and raw node ref cleanup.

## Important APIs/data structures
- `jffs2_erase_pending_blocks()` drives erase completion processing and starts pending erases.
- `jffs2_free_jeb_node_refs()` removes all raw node refs associated with an eraseblock.
- Internal helpers include `jffs2_erase_block()`, `jffs2_erase_succeeded()`, `jffs2_erase_failed()`, `jffs2_block_check_erase()`, and `jffs2_mark_erased_block()`.
- Uses `struct jffs2_eraseblock` accounting fields and the superblock erase lists.

## Control flow
Pending erase processing first handles `erase_complete_list` blocks by verifying they are erased and marking them clean, then starts blocks from `erase_pending_list`. Starting an erase removes all node refs, moves the block to `erasing_list`, updates global accounting, and calls MTD erase. Success moves the block to `erase_complete_list` and wakes GC; immediate retryable failures refile to pending; permanent failures move to `bad_list` or NAND bad-block handling. Marking an erased block verifies all bytes are erased, writes an OOB or in-band cleanmarker, updates free accounting, and moves the block to `free_list`.

## Dependencies
- Uses Linux MTD erase/read/point APIs, CRC, slab allocation, scheduling, and locking.
- Depends on nodelist helpers for raw node refs, inode cache removal, accounting checks, and cleanmarker writes.
- NAND/write-buffer behavior depends on `jffs2_cleanmarker_oob()`, badblock, and cleanmarker helpers declared in nodelist-related headers.

## Integration points
- GC and node management call `jffs2_erase_pending_blocks()` when dirty blocks can be reclaimed.
- `jffs2_garbage_collect_trigger()` is used to wake background GC after successful erase transitions.
- Raw node refs are removed from inode or xattr chains before a block is erased.
- Debug sanity/paranoia checks validate accounting after cleanmarker insertion.

## Risks
- Correctness depends on paired `erase_free_sem` and `erase_completion_lock` updates around list and accounting transitions.
- Failure to remove raw refs from inode chains before freeing refblocks can leave dangling pointers.
- Post-erase verification may use `mtd_point()` arithmetic over raw mapped memory; fallback read path must catch devices that cannot point.
- Bad-block handling differs for NAND/OOB cleanmarker devices and can refile blocks multiple times before declaring bad.

## Test/build signals
- Erase-heavy tests should observe blocks moving through pending, erasing, complete, checking, free, and bad lists without accounting mismatches.
- MTD fault injection for `-ENOMEM`, `-EAGAIN`, `-EROFS`, short reads, and failed cleanmarker writes is valuable.
- Build coverage should include NAND write-buffer and non-NAND cleanmarker configurations.
