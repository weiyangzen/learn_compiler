# Research: sources/linux/drivers/block/brd.c

## Purpose
`brd.c` implements the in-memory RAM disk block driver. Each `brd` device presents a block device whose contents are backed by lazily allocated memory pages stored in an xarray.

## Important APIs/data structures
- `struct brd_device` is the core per-device object. It holds the disk number, `gendisk`, list linkage, an `xarray brd_pages`, and a page count.
- `brd_lookup_page()` performs lockless xarray lookup with RCU and page reference acquisition for a sector.
- `brd_insert_page()` allocates and inserts a zeroed backing page on demand for writes.
- `brd_rw_bvec()` is the per-segment data path. It maps the bio vector, finds or allocates the backing page, and copies data in or out.
- `brd_submit_bio()` is the block operation entry point and handles discard separately through `brd_do_discard()`.
- `brd_alloc()`, `brd_probe()`, `brd_init()`, and `brd_cleanup()` manage lifecycle and dynamic instantiation.

## Control flow
- Module init in `brd_init()` normalizes `max_part`, creates a debugfs directory, registers the `RAMDISK_MAJOR` block major, and optionally pre-allocates `rd_nr` devices.
- Device creation flows through `brd_alloc()`: allocate `struct brd_device`, initialize the xarray, create an optional debugfs page counter, allocate a disk with queue limits, set `submit_bio`, set capacity from `rd_size`, and publish with `add_disk()`.
- Runtime I/O enters via `brd_submit_bio()`. Discard requests call `brd_do_discard()` to erase fully covered pages from the xarray. Other bios loop until `bio->bi_iter.bi_size` is exhausted, delegating each chunk to `brd_rw_bvec()`.
- `brd_rw_bvec()` caps transfers to page boundaries in both the bio and the backing store, uses lazy page allocation for writes, returns zero-filled data for sparse reads, and advances the bio iterator incrementally.
- Module exit unregisters the block major, deletes all disks, frees xarray pages, and destroys device objects.

## Dependencies
- Linux block layer: `block_device_operations`, `blk_alloc_disk`, `submit_bio` callback model, discard queue limits.
- Memory and page APIs: `alloc_page`, `get_page_unless_zero`, `memcpy_to_page`, `memcpy_from_page`, `highmem` mapping helpers.
- `xarray` provides sparse page indexing keyed by `sector >> PAGE_SECTORS_SHIFT`.
- Optional `debugfs` is used to expose `brd_nr_pages` per device.

## Integration points
- Devices register under `RAMDISK_MAJOR` and can be created either eagerly from `rd_nr` or lazily through the registered `brd_probe()` callback when users create matching device nodes.
- Queue limits advertise discard support, synchronous behavior, and `REQ_NOWAIT` handling to the block layer.
- Module parameters `rd_nr`, `rd_size`, and `max_part` shape device count, size, and minor partitioning.

## Risks
- Backing storage is demand-paged, so large sparse writes can consume memory unexpectedly; `REQ_NOWAIT` callers can receive `bio_wouldblock_error()` on allocation pressure.
- Device creation is list-based and guarded by `brd_devices_mutex`; duplicate instantiation is explicitly rejected with `-EEXIST`.
- Discard only frees page-aligned fully covered ranges, so partial-page discard leaves residual data.
- There is no persistence or crash recovery by design; data vanishes on module unload or reboot.

## Test/build signals
- The file contains complete module scaffolding with `module_init()`, `module_exit()`, parameter declarations, aliases, and info logs for load/unload.
- Queue-limit setup and debugfs counters are clear build-time/runtime signals that the driver is expected to integrate with standard block tooling (`fdisk`, `mkfs`, discard tests).
- Error handling is straightforward: allocation failures propagate as `-ENOMEM`, duplicate devices as `-EEXIST`, and bio failures as I/O errors.
