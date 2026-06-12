# Research: sources/linux/fs/btrfs/zstd.c

## Purpose
`zstd.c` implements the Btrfs Zstandard compression backend. It computes Btrfs-bounded zstd parameters, manages reusable compression workspaces by level with LRU reclaim, compresses filemap ranges into compressed bios, decompresses compressed bios into page ranges, and supports single-sector decompression.

## Important APIs/Data Structures
- Zstd constants bound the window log and maximum input size, define default/min/max levels, and set workspace reclaim timing.
- `zstd_get_btrfs_parameters()` clamps zstd parameters so the window log does not exceed the Btrfs maximum.
- `struct workspace` stores zstd workspace memory, temporary output buffer, actual and requested levels, last-used time, idle/LRU list nodes, zstd input/output buffers, and selected parameters.
- `struct zstd_workspace_manager` owns the spinlock, global LRU, per-level idle lists, active-level bitmap, wait queue, and reclaim timer.
- `zstd_alloc_workspace_manager()`/`zstd_free_workspace_manager()` allocate and tear down the per-filesystem manager and preallocate one max-level workspace when possible.
- `zstd_get_workspace()`/`zstd_put_workspace()` acquire and return workspaces, reusing higher-level workspaces when safe and waking waiters on max-level workspace return.
- `zstd_alloc_workspace()`/`zstd_free_workspace()` allocate the zstd memory and sector-sized buffer for one workspace.
- `zstd_compress_bio()`, `zstd_decompress_bio()`, and `zstd_decompress()` implement the compression/decompression entry points.
- `btrfs_zstd_compress` advertises levels -15 through 15 and default level 3.

## Control Flow
At manager initialization, `zstd_calc_ws_mem_sizes()` walks supported levels and computes monotonic workspace memory requirements, using the level 1 size for fast negative levels. A max-level workspace is preallocated to preserve forward progress under memory pressure.

Workspace acquisition first scans the active bitmap from the requested level upward, allowing reuse of a larger workspace. If no idle workspace exists, it attempts allocation under a NOFS allocation context. On allocation failure, it sleeps on the manager wait queue and retries. Returning a workspace places it back on the per-level idle list, optionally updates LRU state, arms the reclaim timer, and wakes waiters when a max-level workspace is returned.

The reclaim timer runs in softirq context, scans the LRU from oldest entries, skips workspaces currently requested/in use, frees expired idle workspaces, clears active bits for empty levels, and re-arms itself while reclaimable entries remain.

Compression initializes a zstd stream with clamped parameters for the requested level and input length. It maps input folios from the filemap, allocates output folios, streams input to output, queues full output folios into the bio, rejects expansion with `-E2BIG`, then ends the stream and queues the final partial output.

Bio decompression initializes a zstd dstream, maps compressed bio folios one at a time, decompresses into the sector-sized workspace buffer, and hands each produced span to `btrfs_decompress_buf2page()`. Single-sector decompression uses the same workspace buffer and zero-fills the destination when output is short.

## Dependencies
The file depends on Linux bio, bitmap, zstd, mm/folio mapping, wait queues, timers, spinlocks, scheduler, slab/vmalloc allocation, and refcount headers. Local dependencies include Btrfs misc helpers, filesystem state, inode wrappers, compression helpers, and superblock access for single-folio decompression.

## Integration Points
- The generic Btrfs compression framework stores the manager in `fs_info->compr_wsm[BTRFS_COMPRESS_ZSTD]` and calls the workspace, compress, and decompress entry points.
- Filemap input and compressed output folios are handled through Btrfs compression helpers shared with other compression backends.
- Compressed bios provide the embedded `btrfs_bio`, inode, start, len, and output bio used by compression/decompression.
- The workspace manager relies on filesystem lifetime for allocation/free and on the workqueue concurrency limit noted in the comments for bounding workspace growth.

## Risks
- Workspace reuse depends on monotonic memory sizing by clipped level; incorrect sizing can let a lower-memory workspace serve a higher-memory request.
- Reclaim timer locking must not race with get/put paths; freed workspaces must be removed from both LRU and idle lists.
- The max-level workspace is the forward-progress fallback; reclaim or put logic must not make all workspaces unavailable under memory pressure.
- Compression and decompression must unmap kmap-local input and put folios on every exit path.
- Zstd output expansion must return `-E2BIG` before storing an extent that is not smaller than the original.
- `zstd_decompress()` returns the zstd stream result on success-like paths unless short output forces `-EIO`; callers depend on the destination being zero-filled for missing bytes.

## Test/Build Signals
- Build signals include zstd API compatibility, timer/waitqueue manager compilation, and compression-level table linkage.
- Workspace tests should cover negative, zero, low, and max levels; reuse of larger workspaces; allocation failure wait/retry; LRU timer reclaim; and manager teardown with idle workspaces.
- Compression tests should cover multi-folio input, full and partial output folios, incompressible data returning `-E2BIG`, zstd stream errors, and bio-add failures.
- Decompression tests should cover multi-folio compressed bios, frame end handling, corrupt input returning `-EIO`, early/short output zero-fill, and one-sector decompression.
