# Research: sources/linux/fs/erofs/zdata.c

## Purpose

This file implements the compressed EROFS read path. It groups logical read requests into physical compressed clusters, manages cached compressed folios, submits bios or file/fscache I/O, decompresses pclusters, completes target folios, handles readahead, and initializes the global compressed-data subsystem.

## Important APIs/Data Structures

- `struct z_erofs_pcluster` is the core compressed-unit object. It stores physical position, compressed size, output length, algorithm, partial-decode flags, compressed input bvecs, output bvec chains, a mutex, and a lockref.
- `struct z_erofs_frontend` is the request-building state for one read or readahead operation. It carries the current inode, mapping result, pcluster chain, bvec iterator, page pool, and in-place I/O candidates.
- `struct z_erofs_decompressqueue` describes a chain of pclusters waiting for I/O completion or decompression, with sync completion or worker state.
- `struct z_erofs_backend` is the decompression-side state: compressed page array, decompressed page array, secondary output bvecs, and temporary page pool.
- `z_erofs_aops` exports `.read_folio = z_erofs_read_folio` and `.readahead = z_erofs_readahead`.
- `z_erofs_init_subsystem()`, `z_erofs_exit_subsystem()`, and `z_erofs_init_super()` set up decompressor backends, slab pools, worker queues, optional per-CPU kthreads, and the per-superblock managed cache inode.

## Control Flow

- Subsystem init creates decompressor support, pcluster slab caches sized for different compressed page counts, and a high-priority unbound workqueue.
- Superblock init optionally starts per-CPU workers, creates an internal managed-cache inode, installs `z_erofs_cache_aops`, and initializes `managed_pslots`.
- `z_erofs_read_folio()` and `z_erofs_readahead()` create a frontend, optionally expand readmore windows, scan folios in reverse order for metadata locality, end the current pcluster, submit queued work, release metadata buffers and page-pool pages, and drop shared-inode refs.
- `z_erofs_scan_folio()` maps the folio range with `z_erofs_map_blocks_iter()`, handles fragments and holes directly, or attaches output pages to a pcluster for decompression.
- `z_erofs_pcluster_begin()` either finds an existing pcluster in `managed_pslots`, registers a new one, or handles inline metadata-compressed input.
- `z_erofs_submit_queue()` builds submit and bypass queues, fills bio vectors from managed cache, in-place pages, or short-lived pages, submits I/O through block, file-backed, or fscache paths, and kicks decompression.
- `z_erofs_decompress_pcluster()` parses output and input bvecs, calls the selected decompressor, completes all output folios, recycles temporary pages, resets pcluster state, and either frees or releases the pcluster.

## Dependencies

- `compress.h` supplies decompressor registration, algorithm table `z_erofs_decomp`, crypto accelerator control, and decompression request structures.
- `zmap.c` supplies `z_erofs_map_blocks_iter()` and mapping flags such as mapped, meta, fragment, partial, and algorithm format.
- `zutil.c` supplies temporary page allocation/release, global shrink accounting, and `z_erofs_shrink_scan()` integration.
- Kernel infrastructure includes XArray, folios, bios, workqueues, kthread workers, CPU hotplug, RCU, PSI memstall tracking, readahead, and address-space operations.
- EROFS device paths branch through block I/O, file-backed I/O, or fscache submission helpers.

## Integration Points

- `super.c` calls `z_erofs_init_subsystem()` at module init and `z_erofs_init_super()` during mount.
- `sysfs.c` can tune `sync_decompress` and invoke shrink/drop-cache behavior that affects managed compressed folios.
- The EROFS inode address-space operations use `z_erofs_aops` for compressed files.
- The managed-cache inode allows compressed input data to be cached independently of file data pages and reclaimed through `zutil.c`.
- Optional per-CPU kthreads are used when decompression is triggered from atomic context; otherwise synchronous or workqueue execution is selected dynamically.

## Risks

- Pcluster lifetime is concurrency-heavy: XArray lookup, lockref references, RCU freeing, lock ordering, and shrinker removal must remain consistent.
- The ready queue can split into submit and bypass chains. Mishandling `pcl->next` can lose decompression work or process pclusters twice.
- In-place I/O reuses destination file pages as compressed input when safe; incorrect exclusivity checks could corrupt output or race with asynchronous queues.
- Error propagation must complete every online folio even after I/O or decompression failures, or readers can hang waiting for folio completion.
- Managed-cache folio private pointers are used as pcluster hints; release and invalidate operations must detach them before pcluster deletion.
- Atomic-context decompression fallback changes `sync_decompress` from auto to force-on, so workload behavior can change after encountering atomic constraints.

## Test/Build Signals

- Build signal: compile with and without `CONFIG_EROFS_FS_PCPU_KTHREAD`, `CONFIG_HOTPLUG_CPU`, fscache, and file-backed EROFS support.
- Read-path tests should cover single-page reads, multi-page pclusters, partial reads, readahead, fragments, ztailpacking, inline metadata compressed data, holes, and managed-cache hits.
- Error tests should inject bio failures, decompressor errors, allocation failures, and corrupted mapping sizes to verify folio completion and errno behavior.
- Reclaim tests should exercise `z_erofs_cache_release_folio()`, invalidation, and `z_erofs_shrink_scan()` while reads are active.
- Runtime signals include EROFS tracepoints for read_folio/readahead and map-blocks plus absence of stuck locked folios after failed reads.
