# Research: sources/linux/drivers/block/zram/zram_drv.c

## Purpose
`zram_drv.c` implements the zram block device: a RAM-backed block device that compresses pages before storing them, optionally writes selected pages to a backing block device, and exposes a sysfs/debugfs control plane for sizing, compression policy, writeback, recompression, statistics, and device lifecycle management.

## Important APIs/data structures
- `struct zram`: per-device state holding the slot table, `zs_pool`, compression backends, `gendisk`, RW semaphore, limits, stats, optional writeback state, and optional debugfs directory.
- `struct zram_table_entry`: per-page metadata storing the zsmalloc handle, packed flags/size bits, optional access time, and a lockdep map.
- Slot helpers: `slot_lock()`, `slot_trylock()`, `slot_unlock()`, `get_slot_handle()`, `set_slot_size()`, `test_slot_flag()`, `set_slot_comp_priority()`.
- Compression/storage path: `zram_write_page()`, `zram_read_page()`, `read_from_zspool()`, `write_incompressible_page()`, `write_same_filled_page()`.
- Block layer entry points: `zram_submit_bio()`, `zram_bio_read()`, `zram_bio_write()`, `zram_bio_discard()`, `zram_open()`, `zram_slot_free_notify()`.
- Sysfs/device control: `disksize_store()`, `reset_store()`, `comp_algorithm_store()`, `algorithm_params_store()`, `writeback_store()`, `recompress_store()`, `hot_add_show()`, `hot_remove_store()`.
- Writeback helpers under `CONFIG_ZRAM_WRITEBACK`: `struct zram_wb_ctl`, `struct zram_wb_req`, `backing_dev_store()`, `zram_writeback_slots()`, `read_from_bdev()`.
- Recompression helpers under `CONFIG_ZRAM_MULTI_COMP`: `scan_slots_for_recompress()`, `recompress_slot()`, `recompress_store()`.

## Control flow
- Module init via `zram_init()` registers CPU hotplug hooks for compressors, creates the `zram-control` class, registers the block major, creates debugfs, and pre-creates `num_devices` devices with `zram_add()`.
- `zram_add()` allocates `struct zram`, inserts it into the `idr`, allocates a `gendisk`, installs `zram_devops`, initializes defaults, and publishes the disk with `device_add_disk()`.
- A device remains uninitialized until sysfs `disksize_store()` is called. That path allocates the slot table and zsmalloc pool in `zram_meta_alloc()`, instantiates configured compressors with `zcomp_create()`, and sets capacity.
- Read I/O enters `zram_submit_bio()` then `zram_bio_read()`. Each segment resolves the page index/offset, reads from in-memory compressed state or backing storage via `zram_read_page()`, marks the slot accessed, and completes the bio.
- Write I/O enters `zram_bio_write()`. Full-page writes compress the page in `zram_write_page()`, classify same-filled and incompressible pages specially, allocate zsmalloc storage, replace any previous slot contents with `slot_free()`, and update stats.
- Discard/write-zeroes enters `zram_bio_discard()`, which frees whole-page aligned slots and bumps `notify_free`; partial front fragments are intentionally skipped to avoid read-modify-write overhead.
- Sysfs writeback requests parse selection arguments in `writeback_store()`, collect candidate slots with `scan_slots_for_writeback()`, and asynchronously submit batched backing-device writes through `zram_writeback_slots()`. Completion swaps a slot from zsmalloc storage to a backing-device block and sets `ZRAM_WB`.
- Sysfs recompression requests parse mode/algo/priority in `recompress_store()`, collect candidate slots, and run `recompress_slot()` to re-encode pages with a secondary compressor when it reduces zsmalloc class size or satisfies the threshold.
- Reset/removal paths claim the disk against new opens, sync pending I/O, free compressed metadata and backing-device state in `zram_reset_device()`, and unpublish devices in `zram_remove()` / `destroy_devices()`.

## Dependencies
- Block layer APIs: `gendisk`, `blk_alloc_disk()`, `submit_bio()`, `bio_*`, queue limits, `swap_slot_free_notify`.
- zsmalloc and compressor subsystem: `zs_create_pool()`, `zs_malloc()`, `zs_obj_read_begin()`, `zcomp_create()`, `zcomp_compress()`, `zcomp_decompress()`, `zcomp_stream_get()`.
- VM/memory helpers: page allocation, highmem mapping, `vfree`, `kvzalloc`, `memparse`.
- Sysfs/debugfs/class infrastructure for configuration and observability.
- Optional subsystems:
  - `CONFIG_ZRAM_WRITEBACK`: block-backed spillover, async endio, bitmap block allocator.
  - `CONFIG_ZRAM_MULTI_COMP`: multiple compression backends and recompression workflow.
  - `CONFIG_ZRAM_MEMORY_TRACKING`: debugfs block-state dump and access-time based idle marking.

## Integration points
- Publishes `/dev/zramN` block devices and accompanying `/sys/block/zramN/*` attributes.
- Exposes control-plane hotplug through the `zram-control` class attributes `hot_add` and `hot_remove`.
- Integrates with swap via `swap_slot_free_notify`, allowing swap slot releases to free zram entries opportunistically.
- Integrates with backing block devices through `backing_dev_store()` and read/write bio submission when writeback is enabled.
- Depends on external `zcomp` backend names and per-CPU stream lifecycle managed by the compressor subsystem.

## Risks
- Concurrency is delicate: slot state is protected by per-entry bit locks plus a device-level RW semaphore; stale `ZRAM_PP_SLOT` or `ZRAM_WB` observations are explicitly handled, but this remains a high-risk area for races.
- Stats are updated across several state transitions; mistakes in `slot_free()`, writeback completion, or recompression can silently skew accounting.
- Writeback paths mix async bio completion, block allocation bitmaps, and temporary ownership transfer of post-processing slots; failures must roll back both accounting and block reservations correctly.
- Partial I/O semantics are architecture-sensitive when `PAGE_SIZE != 4096`, and discard intentionally skips unaligned leading/trailing fragments.
- Compressor selection and parameter loading happen only before initialization; invalid algorithm configuration or dictionary loading failures abort setup.
- Reset/removal claims the disk to block new opens, but the code explicitly documents races between reset/device deletion and sysfs reinitialization that require final cleanup passes.

## Test/build signals
- Build-time feature signals:
  - unconditional block driver object with module init/exit,
  - conditional code under `CONFIG_ZRAM_WRITEBACK`, `CONFIG_ZRAM_MULTI_COMP`, and `CONFIG_ZRAM_MEMORY_TRACKING`,
  - `BUILD_BUG_ON(__NR_ZRAM_PAGEFLAGS > sizeof(flags) * 8)` guards packed-flag layout.
- Runtime diagnostics:
  - `pr_err()` on compression/decompression failures and setup failures,
  - sysfs stats via `io_stat`, `mm_stat`, `debug_stat`, and optionally `bd_stat`,
  - optional debugfs `zram/<disk>/block_state` for per-slot inspection.
- Operational signals:
  - successful initialization requires `disksize_store()`,
  - successful writeback requires a configured backing device,
  - successful recompression requires secondary compressor configuration.
