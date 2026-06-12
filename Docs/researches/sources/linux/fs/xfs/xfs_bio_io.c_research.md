# Research: sources/linux/fs/xfs/xfs_bio_io.c

## Purpose
`xfs_bio_io.c` provides a small block-device read/write helper for XFS metadata or utility callers, handling both normal kernel virtual buffers and vmalloc-backed buffers.

## Important APIs/Data Structures
- `bio_max_vecs` derives the number of bio segments needed for a byte count.
- `xfs_rw_bdev` submits a synchronous metadata/sync read or write against a block device, sector, byte count, data pointer, and request operation.

## Control Flow
`xfs_rw_bdev` marks the operation as metadata and sync. Non-vmalloc buffers are delegated to `bdev_rw_virt`. Vmalloc buffers allocate a bio, add vmalloc chunks until the bio fills, chain additional bios as needed, submit previous bios, and finally waits for the last bio with `submit_bio_wait`. Read operations invalidate the kernel vmap range after I/O.

## Dependencies
It depends on block layer bio allocation/submission, vmalloc address detection, vmalloc bio chunk mapping, request flags, and block-device virtual I/O helpers.

## Integration Points
XFS code can use this helper when a contiguous virtual metadata buffer may actually be backed by discontiguous vmalloc pages. It avoids forcing each caller to open-code bio chaining.

## Risks
The function mutates `op` by OR-ing request flags; the later `if (op == REQ_OP_READ)` comparison is risky because `op` no longer equals the bare operation after flags are added. Callers must pass sector/count values aligned for the target device. Bio chaining must ensure all earlier bios complete before the final wait returns.

## Test/Build Signals
Tests should cover read and write using non-vmalloc and vmalloc buffers, counts requiring multiple bios, bio-add short progress, and vmap invalidation after reads. Build coverage should catch signature drift in bio helpers.
