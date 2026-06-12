# Research: sources/linux/fs/jfs/jfs_extent.c

## Purpose

`jfs_extent.c` provides extent allocation helpers for regular file data. It chooses allocation hints, allocates disk blocks, updates the file xtree, handles not-recorded extents, charges quotas, and records delayed/unrecorded extents as real data.

## Important APIs/data structures

- `extAlloc(struct inode *ip, s64 xlen, s64 pno, xad_t *xp, bool abnr)` allocates and inserts or extends a file extent.
- `extHint(struct inode *ip, s64 offset, xad_t *xp)` looks up the previous page's extent and returns it as an allocation hint.
- `extRecord(struct inode *ip, xad_t *xp)` updates an xtree entry, typically changing not-recorded state.
- Private helpers: `extBalloc` retries block allocation at smaller power-of-two sizes, and `extRoundDown` computes that fallback size.
- Key data: `xad_t` for file extents, `JFS_IP(ip)->commit_mutex`, active allocation group tracking, and `JFS_SBI(ip->i_sb)->bmap`.

## Control flow

`extAlloc` rejects read-only filesystems, starts an anonymous transaction, locks the inode commit mutex, clamps the requested length, computes the file offset in blocks, and uses either the supplied hint or `INOHINT`. It asks `extBalloc` for blocks; on success it charges quota, then calls `xtExtend` if the new allocation is physically adjacent to the hinted extent or `xtInsert` otherwise. Failures free blocks and quota charges. On success it updates the caller's `xad_t`, marks the inode dirty, and commits the inode if a sync-list flag was pending.

`extHint` translates a byte offset to the previous page's block offset and uses `xtLookup`. It only returns a hint when the previous page is fully mapped as exactly one page of blocks.

`extRecord` starts an anonymous transaction, serializes through `commit_mutex`, and delegates to `xtUpdate`.

`extBalloc` asks the block map for contiguous space. If the requested length is too large or unavailable, it rounds down until at least one filesystem page of blocks can be allocated.

## Dependencies

The file depends on inode-private state from `jfs_incore.h`, VFS inode helpers, quota helpers, block map allocation (`dbAlloc`, `dbFree`), xtree operations (`xtLookup`, `xtInsert`, `xtExtend`, `xtUpdate`), transaction start helpers, filesystem constants from `jfs_filsys.h`, and error/debug reporting.

## Integration points

- Called by writepage/page allocation paths through the JFS file mapping layer.
- Updates xtree state that is later committed by inode transaction code.
- Coordinates with block allocator allocation-group activity counters to avoid fragmentation when regular files grow.
- Quota accounting mirrors block map allocation and rollback.

## Risks

- The hint-extension fast path depends on matching logical adjacency, physical adjacency, and `XAD_NOTRECORDED` state.
- Allocation fallback can return smaller extents than requested; callers must respect the returned `xad_t` length.
- Anonymous transactions plus `commit_mutex` ordering protect xtree updates; changing ordering risks races with `jfs_commit_inode`.
- Quota and block-free rollback must stay paired on every failure path.

## Test/build signals

- Build signal: prototypes must match `jfs_extent.h` and xtree/block-map APIs.
- Runtime signal: sparse writes, delayed allocation/not-recorded extents, large contiguous writes, ENOSPC fallback, quota exhaustion, and sync-list commit behavior.
- Recovery signal: crash tests around xtree insertion/extension and quota rollback should not leak blocks or expose stale not-recorded data.
