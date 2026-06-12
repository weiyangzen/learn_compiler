# Research: sources/linux/fs/f2fs/data.c

## Purpose
`data.c` implements the F2FS data-page I/O path. It maps logical file blocks to device blocks, submits read and write bios, handles buffered read/write address-space operations, supports direct I/O through iomap, maintains writeback accounting, and coordinates special cases such as inline data conversion, compression, encryption, fs-verity, zoned devices, atomic writes, checkpoint-sensitive writes, and swapfile activation.

## Important APIs/Data Structures
- `f2fs_dblock_aops`: the address-space operations table for data mappings, wiring read folios, readahead, writeback, write begin/end, dirtying, invalidation, bmap, and swap activation hooks into the VFS/MM.
- `f2fs_iomap_ops`: direct-I/O mapping entry point using `f2fs_iomap_begin()`.
- `struct f2fs_io_info`: the central per-I/O descriptor passed through encryption, block allocation, IPU/OPU choice, bio merging, and write submission.
- `struct f2fs_bio_info`: per-type/per-temperature merged write-bio state, including locks, queued bios, last block, and zoned-device completion state.
- `struct f2fs_map_blocks`: logical-to-physical mapping result and control flags used by read, fiemap, direct I/O, preallocation, and bmap paths.
- `struct bio_post_read_ctx`: read-bio postprocessing context that records decrypt, decompress, and verity steps, plus the read bio and original filesystem block address.
- `struct f2fs_folio_state`: private state attached to large folios to track pending page-sized subreads before ending the folio read.
- Initialization/teardown APIs include `f2fs_init_bioset()`, `f2fs_destroy_bioset()`, `f2fs_init_post_read_processing()`, `f2fs_destroy_post_read_processing()`, `f2fs_init_post_read_wq()`, `f2fs_destroy_post_read_wq()`, `f2fs_init_bio_entry_cache()`, and `f2fs_destroy_bio_entry_cache()`.

## Control Flow
Read I/O starts through `f2fs_read_data_folio()` or `f2fs_readahead()`. Inline data is tried first, then `f2fs_mpage_readpages()` maps blocks with `f2fs_map_blocks()` and builds bios with `f2fs_grab_read_bio()`. Single-page reads use `f2fs_read_single_page()`, compressed clusters use `f2fs_read_multi_pages()`, and immutable large folios can use `f2fs_read_data_large_folio()`. Read completion enters `f2fs_read_end_io()`, injects configured faults if requested, then runs decrypt/decompress/verity work either inline, on `post_read_wq`, or on the fs-verity workqueue before `f2fs_finish_read_bio()` updates folios and counters.

Writeback starts at `f2fs_write_data_pages()`, which delegates to `__f2fs_write_data_pages()` and `f2fs_write_cache_pages()`. That scanner batches tagged dirty folios, handles compression clusters, serializes selected writes, and calls `f2fs_write_single_data_page()`. The single-page path validates checkpoint and EOF conditions, handles inline data, then calls `f2fs_do_write_data_page()`. That function chooses in-place update or out-of-place update, encrypts bounce pages when needed, obtains dnode metadata, updates block addresses, and submits via `f2fs_inplace_write_data()` or `f2fs_outplace_write_data()`. Actual bio submission is merged through `f2fs_submit_page_write()` or the IPU helpers and completed by `f2fs_write_end_io()`.

Buffered writes enter `f2fs_write_begin()`, which prepares compression overwrite state if needed, allocates or locks the cache folio, reserves or finds the backing block through `prepare_write_begin()` or `prepare_atomic_write_begin()`, waits for writeback, and reads existing data for partial-block writes. `f2fs_write_end()` marks successful copies dirty, updates atomic flags, and advances inode size.

Block mapping is centralized in `f2fs_map_blocks()`. It first tries the read extent cache, then walks dnodes, validates block addresses, optionally reserves or allocates blocks, merges contiguous ranges, handles holes according to the caller flag, updates extent cache state on precache, waits for writeback for direct I/O, and adjusts mappings for multi-device direct I/O.

## Dependencies
- Linux block and bio APIs: `bio_alloc_bioset()`, `bio_add_folio()`, `blk_crypto_submit_bio()`, `REQ_*` flags, `blk_plug`, and zoned-device helpers.
- VFS/MM APIs: folios, address-space operations, writeback control, readahead, filemap invalidation, dirty tags, iomap, fiemap, and swap extent registration.
- F2FS internals from sibling modules: node lookup and dnode mutation, segment allocation, checkpoint state, GC writeback waits, inline data, compression, extent cache, iostat, tracepoints, orphan/atomic-write flags, and device mapping.
- Optional feature dependencies are conditional on encryption, fs-verity, compression, swap, and zoned block-device configuration.

## Integration Points
- VFS and page cache call `f2fs_dblock_aops` for regular file data operations.
- Direct I/O and iomap users call `f2fs_iomap_ops`.
- Directory, GC, fiemap, swap, and bmap paths rely on `f2fs_find_data_folio()`, `f2fs_get_lock_data_folio()`, `f2fs_get_new_data_folio()`, and `f2fs_map_blocks()`.
- Segment allocation and checkpoint logic integrate through `f2fs_allocate_data_block()`, valid-block accounting, `f2fs_balance_fs()`, checkpoint readiness checks, and `f2fs_stop_checkpoint()` on write failures.
- Encryption, compression, and verity are layered into the same bio lifecycle, so read completion ordering is part of the module's external contract.

## Risks
- Lock ordering is delicate. The file explicitly calls out data-folio to node-folio ordering, uses `f2fs_lock_op()`/`node_change`, and has retry paths to avoid deadlocks between page locks, checkpoint, and node mutation.
- Block-address validation failures return corruption errors and can trigger fsck-needed handling in callers; any missing validation risks bad device I/O.
- Read postprocessing must preserve ordering between decryption, decompression, and verity. Compressed pages are verified differently from ordinary pages, so regressions can show up as silent data integrity failures.
- Bio merging must respect physical contiguity, block device boundaries, crypto DUN contiguity, operation flags, maximum I/O size, and zoned write rules.
- Writeback behavior changes filesystem consistency: directory/quota pages are checkpoint-controlled, fsync-strict modes depend on metadata markings, and checkpoint errors deliberately redirty or stop checkpointing.
- Swap activation can migrate blocks and pin files; incorrect alignment or hole handling can expose unsupported swap layouts.

## Test/Build Signals
- Build signals include configuration coverage for `CONFIG_F2FS_FS_COMPRESSION`, `CONFIG_FS_ENCRYPTION`, `CONFIG_FS_VERITY`, `CONFIG_SWAP`, and `CONFIG_BLK_DEV_ZONED`.
- Runtime signals include F2FS tracepoints for readpage/readpages, writepage/writepages, map blocks, bio submission, bmap, and fiemap.
- Fault-injection paths `FAULT_READ_IO`, `FAULT_WRITE_IO`, `FAULT_SKIP_WRITE`, and checkpoint-error handling are useful stress signals.
- Functional tests should cover buffered read/write, direct I/O, fiemap/bmap, fsync after IPU and OPU writes, inline-data conversion, compressed-file read/write, encrypted and verity files, multi-device mappings, zoned-device end-of-zone submission, and swapfile activation.
