# Research: sources/linux/drivers/md/dm-dust.c

## Purpose

`dm-dust.c` implements the Device Mapper `dust` test target. It remaps bios to a backing device while maintaining an in-memory bad-block list that can fail reads and optionally fail a configured number of writes, emulating media errors for testing recovery paths.

## Important APIs/Data Structures

- `struct badblock` is an rbtree node keyed by logical block number. It also stores `wr_fail_cnt`, the number of writes to fail before the bad block is cleared.
- `struct dust_device` is the target context. It owns the backing `dm_dev`, bad-block rbtree, count, spinlock, block size, sector/block conversion fields, start sector, and mode flags.
- Rbtree helpers include `dust_rb_search()`, `dust_rb_insert()`, `dust_add_block()`, `dust_remove_block()`, and clear/list/query helpers.
- Target hooks are in `dust_target`: constructor/destructor, map, message, status, ioctl preparation, and device iteration.

## Control Flow

- `dust_ctr()` parses `<device_path> <offset> <blksz>`, validates that the block size is at least 512 bytes, power-of-two, and no larger than the target or hard maximum, opens the backing device, initializes the rbtree and lock, and sets max I/O length to one dust block.
- `dust_map()` remaps the bio to the backing device and target offset, then routes reads through `dust_map_read()` and writes through `dust_map_write()`.
- Reads fail with `DM_MAPIO_KILL` only when `fail_read_on_bb` is enabled and the block is present in the bad-block tree.
- Writes to bad blocks decrement `wr_fail_cnt` and fail while the count remains positive. Once the count is zero, a write removes the bad-block entry and the bio is remapped.
- `dust_message()` provides runtime control: enable/disable read failures, add/remove/query/list/clear bad blocks, count bad blocks, and toggle quiet logging.
- `dust_dtr()` clears all bad blocks, releases the device, and frees the context.

## Dependencies

- Device Mapper APIs for target lifecycle, messages, status, target offsets, max I/O length, special bio counts, lower-device ownership, and ioctl forwarding.
- Linux rbtree, spinlock, module, block-device size, and sector helpers.

## Integration Points

- Runtime control happens through dm target messages, making the bad-block list mutable without reloading the table.
- `STATUSTYPE_INFO` exposes device name, active failure mode, and quiet/verbose mode; `STATUSTYPE_TABLE` emits the backing device, offset, and block size.
- `prepare_ioctl()` forwards ioctls only when the mapping covers the whole backing device with zero offset.
- `iterate_devices()` exposes the backing range to dm stacking.

## Risks

- The bad-block list is memory-only. Table reload, target destruction, or system reboot loses the fault set.
- `fail_read_on_bb` gates both read failure and write-side bad-block handling; disabled mode bypasses failures and write clearing.
- Block bounds checking in messages compares against backing-device block count, so off-by-one behavior around the last block should be tested carefully.
- `__dust_clear_badblocks()` asserts count/tree consistency with `BUG_ON()`, so corruption of `badblock_count` is severe.

## Test/Build Signals

- Build signal is successful `module_dm(dust)` registration.
- Message tests should cover add/remove/query/list/count/clear, duplicate adds, missing removals, quiet mode, invalid block sizes, and invalid block numbers.
- Runtime tests should verify read failures only after `enable`, write failure countdown behavior, automatic clearing after writes, and correct ioctl forwarding only for full-device mappings.
