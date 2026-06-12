# Research: sources/linux/drivers/mtd/mtdpstore.c

## Purpose

This file implements the MTD backend for `pstore/blk`, storing persistent kernel log records in zones on a selected MTD partition. It tracks used, removed, and bad regions in bitmaps so normal pstore operations can erase lazily while panic-time writes avoid unsafe bad-block probing.

## Important APIs/Data Structures

- `struct mtdpstore_context` is the singleton backend state: selected MTD index, `pstore_blk_config`, `pstore_device_info`, `struct mtd_info *`, and `rmmap`, `usedmap`, and `badmap` bitmaps.
- `mtdpstore_read`, `mtdpstore_write`, `mtdpstore_erase`, and `mtdpstore_panic_write` are assigned to `cxt->dev.zone` and form the pstore block-device callback surface.
- `mtdpstore_block_isbad` caches bad eraseblocks in `badmap`; `mtdpstore_panic_block_isbad` uses only that cache for panic safety.
- `mtdpstore_flush_removed` and `mtdpstore_flush_removed_do` commit lazy deletion by erasing blocks and writing back still-used records.
- `mtdpstore_notifier` hooks MTD add/remove events through `register_mtd_user`.

## Control Flow

- `mtdpstore_init` reads the pstore block config, requires a non-empty device and nonzero `kmsg_size`, parses the device as an index if possible, then registers an MTD notifier.
- `mtdpstore_notify_add` matches either the configured MTD name or index, validates partition size, eraseblock size, and write alignment, allocates the three bitmaps, wires the zone callbacks, and calls `register_pstore_device`.
- Reads skip cached or detected bad blocks, read the requested zone in chunks, tolerate ECC errors enough to return available data, mark the zone used or unused based on erased contents, and run the free-zone security check.
- Writes reject bad or already-used zones, call `mtd_write`, mark the zone used, and call `mtdpstore_security` to guarantee at least one writable zone remains.
- Erase requests clear the zone from `usedmap`; if other zones in the eraseblock are still used, the block is marked removed for later flush, otherwise the eraseblock is erased immediately.
- `mtdpstore_notify_remove` flushes removed records, unregisters from pstore, and clears the active MTD pointer and index.

## Dependencies

- Uses MTD core operations: `mtd_read`, `mtd_write`, `mtd_erase`, `mtd_panic_write`, and `mtd_block_isbad`.
- Integrates with pstore block APIs from `<linux/pstore_blk.h>`, especially `pstore_blk_get_config`, `register_pstore_device`, and `unregister_pstore_device`.
- Relies on kernel bitmap helpers, `devm_kcalloc`, alignment macros, and MTD notifier registration.

## Integration Points

- The backend is selected by the pstore block config `device` value, either an MTD name or numeric index.
- The pstore layer calls the zone callbacks with offsets based on `kmsg_size`; this driver assumes `kmsg_size <= erasesize` and aligned to `mtd->writesize`.
- The MTD notifier allows the backend to attach after the target partition appears and to detach before the partition disappears.
- Panic paths depend on pre-populated `badmap` and `usedmap` state from earlier normal operation.

## Risks

- Panic writes cannot call `mtd_block_isbad`, so a bad block discovered only during panic may still be attempted unless it was cached earlier.
- Lazy deletion rewrites valid records after erasing a block; failures in that path can lose retained logs.
- `mtdpstore_flush_removed_do` reads one eraseblock but writes each used zone from the start of the cached buffer, so offset handling deserves scrutiny if records are not at the beginning of the eraseblock.
- The singleton context means only one pstore MTD backend instance is supported.
- Incorrect `kmsg_size`, write-size alignment, or eraseblock sizing causes attach failure.

## Test/Build Signals

- Build signal: `module_init(mtdpstore_init)` and `module_exit(mtdpstore_exit)` should compile with `CONFIG_PSTORE_BLK` and MTD support.
- Attach signal: logs should show `Attached to MTD device <n>` after the configured partition appears.
- Runtime signal: creating, reading, and deleting pstore dmesg records should update `usedmap` and `rmmap`, and MTD removal should flush pending removals.
- Failure signal: bad blocks, short writes, and read I/O errors are converted to `-ENOMSG` or `-EIO`, which should be covered by MTD fault-injection or bad-block tests.
