# Research: sources/linux/drivers/md/dm-ebs-target.c

## Purpose

`dm-ebs-target.c` implements the Device Mapper `ebs` target, which emulates a smaller logical block size over a backing device with a larger underlying block size. It uses `dm-bufio` to handle partial-block read, write, and discard operations while allowing aligned full-block I/O to pass through.

## Important APIs/Data Structures

- `struct ebs_c` is the target context. It stores the backing `dm_dev`, `dm_bufio_client`, ordered workqueue, pending bio list, lock, start sector, emulated block size, underlying block size, block shift, and whether the underlying size was explicit.
- Sector/block helpers include `__sector_to_block()`, `__block_mod()`, `__nr_blocks()`, and `__ebs_check_bs()`.
- Bufio I/O helpers include `__ebs_rw_bvec()`, `__ebs_rw_bio()`, `__ebs_discard_bio()`, `__ebs_forget_bio()`, and the worker `__ebs_process_bios()`.
- Target hooks are in `ebs_target`: constructor/destructor, map, postsuspend, status, I/O hints, ioctl preparation, and device iteration.

## Control Flow

- `ebs_ctr()` parses `<dev_path> <offset> <ebs> [<ubs>]`, validates power-of-two block sizes, opens the backing device, derives the underlying block size when not specified, requires the start offset to align to the underlying block size, creates a `dm-bufio` client sized to the underlying block, and starts an ordered workqueue.
- `ebs_map()` remaps the bio to the backing device. Flush bios pass through. Partial or overlapping underlying-block I/O, and the test case where emulated size equals underlying size, are queued to the worker. Fully aligned I/O forgets cached buffers and is remapped directly.
- The worker prefetches blocks for reads and boundary blocks for misaligned writes, then processes each bio through bufio read/write/discard helpers.
- Writes copy bio data into bufio buffers and mark them dirty. After processing all bios, dirty buffers are written before ending bios to honor `REQ_FUA` and `REQ_SYNC` expectations.
- Discards forget affected cached buffers and issue lower-device discards only for complete underlying blocks, trimming partial first and last blocks.
- `ebs_postsuspend()` resets the bufio client to drop cached state across suspend.

## Dependencies

- Device Mapper target APIs and lower-device ownership.
- `dm-bufio` for cached block reads, new buffers, dirty writeback, discard, prefetch, and buffer forgetting.
- Linux workqueue, bio list, spinlock, queue limits, block-size helpers, and cache flush helpers.

## Integration Points

- Table format exposes emulated and optional underlying block sizes in units of 512-byte sectors.
- `ebs_io_hints()` advertises logical block size as the emulated size and physical block size as the underlying size.
- `prepare_ioctl()` forwards ioctls only for full-device, zero-offset mappings.
- `iterate_devices()` reports the backing device range, and status reconstructs the table with or without explicit underlying block size.

## Risks

- Bufio cache coherency depends on calling `__ebs_forget_bio()` before direct aligned I/O and discards. Missing forgets can expose stale data.
- Partial writes require read-modify-write and writeback before bio completion; errors during dirty writeback affect all queued writes.
- The target limits emulated block size to fit in a page, so larger emulation requests fail at table load.
- Because processing is ordered through a single workqueue, workloads heavy in partial I/O may serialize more than the underlying device would.

## Test/Build Signals

- Build signals include `module_dm(ebs)` and linkage against `dm-bufio`.
- Table tests should cover explicit and derived underlying sizes, invalid power-of-two values, page-size limits, offset alignment, and equal emulated/underlying size.
- Runtime tests should exercise aligned pass-through, partial reads, partial writes spanning block boundaries, discard trimming, postsuspend cache reset, and queue-limit reporting.
