# Research: sources/linux/fs/ext4/indirect.c

## Purpose
`indirect.c` implements block mapping, allocation, truncation, and hole punching for ext4 inodes that do not use extents. These are legacy indirect, double-indirect, and triple-indirect block trees rooted in `EXT4_I(inode)->i_data`.

## Important APIs and Data Structures
The local `Indirect` structure records a pointer slot, its little-endian key, and the buffer head containing it. Public functions are `ext4_ind_map_blocks()`, `ext4_ind_trans_blocks()`, `ext4_ind_truncate()`, and `ext4_ind_remove_space()`.

Mapping helpers include `ext4_block_to_path()`, `ext4_get_branch()`, `ext4_find_near()`, `ext4_find_goal()`, `ext4_blks_to_allocate()`, `ext4_alloc_branch()`, and `ext4_splice_branch()`. Truncation helpers include `ext4_ind_truncate_ensure_credits()`, `ext4_find_shared()`, `ext4_clear_blocks()`, `ext4_free_data()`, and `ext4_free_branches()`.

The code works with `struct ext4_map_blocks`, `struct ext4_allocation_request`, buffer heads for indirect blocks, journal handles, ext4 block validity checks, and inode `i_data_sem`.

## Control Flow
`ext4_ind_map_blocks()` translates a logical block to offsets through the indirect tree. It reads the branch under the caller-held `i_data_sem`. If the branch is complete, it returns the physical block and coalesces contiguous blocks up to the indirect-block boundary. If lookup finds a hole and allocation is not requested, it reports a hole length. If allocation is requested, it rejects bigalloc non-extent allocation, chooses a goal, allocates required indirect and data blocks into an unattached branch, then splices the final missing pointer into the existing tree atomically under journaling.

`ext4_ind_truncate()` computes the first block beyond the new size, removes extent-status cache entries, updates `i_disksize`, frees partially shared branches, then frees whole indirect, double-indirect, and triple-indirect subtrees beyond the truncation point. `ext4_ind_remove_space()` performs similar branch-walking for punch-hole ranges with separate start and end paths, freeing only blocks inside the requested logical range.

`ext4_free_data()` batches contiguous physical data blocks for freeing. `ext4_free_branches()` recursively descends indirect levels bottom-up, frees child data or metadata, journals parent pointer zeroing, and ensures revoke records for metadata blocks when needed.

## Dependencies
The file depends on ext4 journaling wrappers, truncate helpers, buffer-head I/O, DAX headers, tracepoints, block allocation/freeing functions, extent-status cache removal, preallocation discard, and block validity checks. It assumes callers take `i_data_sem` in read mode for lookup and write mode for allocation or tree mutation.

## Integration Points
The main ext4 block mapping path calls `ext4_ind_map_blocks()` for inodes without `EXT4_INODE_EXTENTS`. Truncate and punch-hole paths call `ext4_ind_truncate()` and `ext4_ind_remove_space()` for legacy-mapped files. Allocation uses mballoc through `ext4_mb_new_blocks()` and metadata allocation through `ext4_new_meta_blocks()`. Journal credit management integrates with truncate restarts.

## Risks
Indirect tree mutation is crash-sensitive. The allocation path intentionally builds a disconnected branch first, then links it with one pointer update; violating that order can leak blocks or expose uninitialized trees. Truncation can touch huge trees, so journal credit restart logic must not deadlock with `i_data_sem` or lose write access to parent buffers.

Block validation is critical because corrupted indirect pointers can otherwise free arbitrary blocks. Bigalloc is rejected for non-extent allocation; bypassing that would violate cluster accounting. Hole-punch logic is complex when start and end paths converge at different depths, making off-by-one errors likely around exclusive end blocks.

## Test and Build Signals
Build coverage includes legacy non-extent configurations and tracepoint signatures. Runtime tests should create non-extent files, map direct/indirect/double/triple blocks, allocate across indirect boundaries, truncate at direct and indirect boundaries, punch holes within one indirect block and across levels, inject corrupted indirect block references, and run crash-recovery tests around allocation and truncation.
