# Research: sources/linux/drivers/mtd/mtdoops.c

## Purpose
This file implements an MTD-backed kernel oops/panic log recorder. It registers a `kmsg_dumper`, stores fixed-size records with sequence and timestamp headers on a selected MTD device, rotates through eraseblocks, and handles bad blocks.

## Important APIs/Data Structures
Module parameters are `record_size`, `mtddev`, and `dump_oops`. `struct mtdoops_hdr` stores sequence, magic, and timestamp. The static `mtdoops_context` holds the dumper, target MTD index/name, erase/write work items, selected MTD, page counts, next page/count, used-page bitmap, and record buffer. Helpers track used pages, erase blocks, select the next write position, and write records.

## Control Flow
`mtdoops_init()` validates parameters, parses numeric `mtddev` when provided, allocates the record buffer, initializes work items, and registers an MTD notifier. `mtdoops_notify_add()` matches the target MTD by name or index, validates size and erase geometry, allocates a used-page bitmap, registers the `kmsg_dumper`, scans existing records with `find_next_position()`, and attaches the device. `mtdoops_do_dump()` copies the kernel log into the buffer; panics write immediately via `mtd_panic_write()`, while oopses schedule work unless disabled. Writes mark pages used and advance; erase work prepares the next eraseblock and marks bad blocks when erase repeatedly fails. Removal unregisters the dumper, clears the MTD pointer, and flushes work.

## Dependencies
The file depends on MTD notifier APIs, MTD read/write/erase/bad-block/panic-write operations, kmsg dump infrastructure, vmalloc, workqueues, and timekeeping.

## Integration Points
It registers as an MTD user through `register_mtd_user()` and is notified by `mtdcore.c`. It uses public MTD wrappers, so partition offsets and bad-block semantics are handled by the core and lower drivers. Panic writes require underlying driver support for `_panic_write`.

## Risks
The selected MTD is limited to 8 MiB and must have eraseblocks at least as large as `record_size`. Panic-time write support is optional; without it, panic records cannot be saved. The used-page bitmap and record scan assume the fixed header format and sequence wrap heuristics. Workqueue erases must not race with device removal, hence the remove path flushes work after clearing `mtd`.

## Test/Build Signals
The object is selected by `CONFIG_MTD_OOPS`. Tests should cover parameter validation, attach by name and numeric index, scan of empty and populated devices, oops scheduled writes, panic immediate writes, bad-block skipping/marking, and MTD removal cleanup.
