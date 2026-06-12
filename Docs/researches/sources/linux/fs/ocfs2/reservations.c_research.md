# Research: sources/linux/fs/ocfs2/reservations.c

## Purpose
`reservations.c` implements OCFS2 allocation reservation windows. Reservations reserve ranges of free bits in an allocator bitmap to improve locality and reduce fragmentation for future allocations. The implementation tracks non-overlapping reservation windows in an rbtree and maintains an LRU list for reclaiming older windows when no free gap is available.

## Important APIs/Data Structures
- `resv_lock`: global spinlock protecting all reservation maps and reservations in this file.
- `struct ocfs2_alloc_reservation`: reservation window state, including rbtree node, start/length, last allocation start/length, LRU node, and flags.
- `struct ocfs2_reservation_map`: rbtree root, backing disk bitmap pointer, superblock pointer, bitmap length, and LRU list.
- `ocfs2_resv_init_once()`: initializes a reservation object.
- `ocfs2_resv_set_type()`: marks temporary or directory reservation type flags.
- `ocfs2_resmap_init()`, `ocfs2_resmap_restart()`, and `ocfs2_resmap_uninit()`: reservation-map lifecycle.
- `ocfs2_resmap_resv_bits()`: finds or returns a valid reservation window for an allocation request.
- `ocfs2_resmap_claimed_bits()`: updates reservation state after bits are actually allocated.
- Debug-only validators under `OCFS2_CHECK_RESERVATIONS` verify ordering, bounds, and conflicts with allocated bits.

## Control Flow
Initialization clears the reservation map, records the superblock, initializes the rbtree root, and sets up the LRU. Restarting a map first discards all existing windows, then installs a new bitmap length and disk bitmap pointer. If reservation support is disabled by mount/superblock levels, restart and allocation operations return without active state.

When an allocation asks for reserved bits, `ocfs2_resmap_resv_bits()` takes `resv_lock`. If the reservation is empty, it computes the desired window size from the filesystem reservation level or directory reservation level. Temporary reservations are sized to the requested allocation to avoid over-reserving. It then calls `ocfs2_resv_find_window()`.

Window search first tries near the last allocation, then from the beginning of the bitmap. `__ocfs2_resv_find_window()` searches gaps between existing rbtree windows and checks the backing disk bitmap for contiguous free zero bits. If no suitable gap exists, `ocfs2_cannibalize_resv()` takes or shrinks the oldest LRU reservation and assigns that space to the current reservation. New windows are inserted into the rbtree and marked at the tail of the LRU.

After allocation, `ocfs2_resmap_claimed_bits()` verifies that the claimed range starts at the reservation start and lies within the reservation. It either discards a fully consumed reservation or advances the start past the consumed range. It records the allocation as `r_last_start` and `r_last_len`, then refreshes LRU position if the reservation remains nonempty.

## Dependencies
The implementation depends on Linux rbtree, list, spinlock, bitops, and OCFS2 bitmap helpers such as `ocfs2_find_next_zero_bit()` and `ocfs2_test_bit()`. It uses `struct ocfs2_super` reservation levels (`osb_resv_level` and `osb_dir_resv_level`) and tracepoints from `ocfs2_trace.h`.

## Integration Points
- Used by OCFS2 allocation paths that can pass an `ocfs2_alloc_reservation` alongside bitmap allocation requests.
- Directory reservation behavior is enabled only when both general and directory reservation levels are nonzero.
- Restart is intended for allocator bitmap changes such as local alloc window slides.
- Claimed-bit reporting must be called by allocation code after successful allocation so the reservation state stays synchronized.

## Risks
- A single global spinlock serializes all reservation maps, which is simple but can become a scalability bottleneck.
- Correctness depends on callers always reporting claimed bits with the same start returned by `ocfs2_resmap_resv_bits()`.
- Debug validators call `BUG()` on detected corruption; production builds omit these deeper checks unless debugfs enables reservation checking.
- The LRU cannibalization policy can shrink unrelated reservations, which is expected but can affect locality for other inodes.
- Temporary reservation sizing must avoid over-reservation or it can fragment the allocator.

## Test/Build Signals
- Build coverage should verify rbtree/list APIs and tracepoint calls compile across configured kernels.
- Debug builds can detect overlapping windows, windows covering allocated disk bitmap bits, bad ordering, empty in-tree windows, and out-of-range reservations.
- Functional tests should exercise disabled reservations, normal allocation and claim, directory reservations, temporary reservations, restart with a new bitmap, full consumption, partial consumption, and no-gap cannibalization.
