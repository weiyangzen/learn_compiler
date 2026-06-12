# Research: sources/linux/drivers/memstick/core/ms_block.c

## Purpose
`ms_block.c` implements the block device driver for legacy Sony MemoryStick storage media. It translates Linux blk-mq requests into MemoryStick TPC transactions, discovers media geometry from boot blocks, builds an in-memory flash translation layer (FTL), handles bad blocks and page status metadata, and exposes each card as an `msblkN` disk.

## Important APIs and Data Structures
- Module parameters: `debug`, `cache_flush_timeout`, and `verify_writes` tune diagnostics, delayed cache flushing, and post-write verification.
- Core per-card state is `struct msb_data` from `ms_block.h`, containing the memstick device, gendisk/queue/tag-set objects, boot/geometry data, FTL bitmaps and LBA-to-PBA table, write cache, workqueue, register window, and state-machine fields.
- Block-device integration uses `msb_bdops`, `msb_mq_ops`, `msb_queue_rq()`, `msb_init_disk()`, `msb_bd_getgeo()`, and `msb_bd_free_disk()`.
- Memstick-driver integration uses `msb_driver`, `msb_id_tbl`, `msb_probe()`, `msb_remove()`, `msb_suspend()`, `msb_resume()`, `msb_check_card()`, `msb_stop()`, and `msb_start()`.
- Protocol state machines are callback handlers: `h_msb_read_page()`, `h_msb_write_block()`, `h_msb_send_command()`, `h_msb_reset()`, and `h_msb_parallel_switch()`.
- FTL helpers include `msb_ftl_initialize()`, `msb_ftl_scan()`, `msb_get_zone_from_lba()`, `msb_get_zone_from_pba()`, `msb_get_free_block()`, `msb_update_block()`, and bitmap accounting helpers.

## Control Flow
Module initialization registers `msb_driver` with the memstick core. On probe, the driver allocates `struct msb_data`, resets the card, optionally switches to parallel mode, reads boot blocks, derives media sizing, initializes cache and FTL structures, reads the factory bad-block table, scans all physical blocks, and then registers a blk-mq disk.

I/O begins in `msb_queue_rq()`, which accepts one request at a time and schedules `msb_io_work()` on an ordered workqueue. The worker maps request scatterlists, converts sector positions to logical block and page offsets, and dispatches to `msb_do_read_request()` or `msb_do_write_request()`. Reads use `msb_cache_read()` and `msb_read_page()`. Writes either replace full blocks immediately with `msb_update_block()` or accumulate partial pages in the write cache until `msb_cache_flush()` merges missing pages and rewrites the whole logical block.

TPC execution is serialized through `msb_run_state_machine()`. Each handler emits one memstick request at a time via `memstick_init_req()` or `memstick_init_req_sg()`, advances `msb->state`, polls card interrupt bits when needed, and exits through `msb_exit_state_machine()`. Errors invalidate the register window so later operations reprogram register addressing.

## Dependencies
- Linux block layer: `blk-mq`, `gendisk`, request queues, queue limits, request completion helpers, and disk geometry.
- Memstick core APIs and protocol structures from `<linux/memstick.h>`.
- Kernel helpers for ID allocation, workqueues, timers, scatterlists, bitmaps, randomness, delays, and endian conversion.
- Local structural definitions and state enums from `ms_block.h`.

## Integration Points
- Registers as a memstick storage driver for legacy, ROM, read-only, write-protected, and Duo storage IDs.
- Calls host callbacks through `card->host->set_param()` for power and interface mode changes.
- Uses `memstick_new_req()`, `memstick_set_drvdata()`, and `memstick_register_driver()` to cooperate with the memstick core.
- Presents storage as `msblk%d` and sets read-only state when card class or boot metadata requires it.
- Stop/start hooks are assigned into `card->stop` and `card->start` so the memstick core can pause queue processing around host events.

## Risks
- The FTL is rebuilt by scanning media at probe; corrupt OOB metadata, power-loss update collisions, or bad-block-table errors can force read-only mode or data loss decisions.
- Partial writes depend on cache flush timing; unexpected removal before flush can lose recently written pages.
- The driver assumes single-threaded I/O and one active request; future queueing changes would need careful locking review.
- Several error paths mark blocks bad or pages damaged based on hardware status; controller glitches can become persistent media metadata changes.
- `msb_resume()` compares reconstructed state under `CONFIG_MEMSTICK_UNSAFE_RESUME`; the memcmp length for `lba_to_pba_table` is expressed as logical block count bytes rather than `count * sizeof(u16)`, which is a review-sensitive detail.

## Test and Build Signals
- Built when the core MemoryStick block driver object including this source is selected by the surrounding memstick core Makefile/Kconfig.
- Runtime success signals include module registration, card probe, successful boot-block scan, FTL scan completion, `device_add_disk()`, and functional `msblkN` reads/writes.
- Useful validation paths are legacy MemoryStick insertion/removal, read-only media, forced write-cache flush, power-management suspend/resume, bad-block/OOB error injection, and blk-mq request completion under partial-transfer errors.
