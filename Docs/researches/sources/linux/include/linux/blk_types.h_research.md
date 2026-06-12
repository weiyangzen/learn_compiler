# Research: sources/linux/include/linux/blk_types.h

## Purpose
`blk_types.h` defines core block-layer data types and constants while avoiding larger include dependency loops. It contains sector geometry constants, `struct block_device`, block status codes, bio structure layout, operation/flag encoding, and operation classification helpers.

## Important APIs/Data Structures
- Sector constants: `SECTOR_SHIFT`, `SECTOR_SIZE`, `PAGE_SECTORS_SHIFT`, `PAGE_SECTORS`, and `SECTOR_MASK`.
- `struct block_device`: disk/queue association, partition range, stats, flags, device object, holder/freeze state, metadata, security, and mapping.
- Status types: `blk_status_t`, `blk_short_t`, and `BLK_STS_*` values for block-layer error classes.
- `struct bio`: block I/O unit with target device, operation flags, priority, status, bvec array/iterator, completion callback, cgroup/crypto/integrity fields, vector counts, and pool reference.
- Bio flags enum: clone, chain, throttling, tracing, accounting, remap, zone-write-plugging, and related state bits.
- Operation encoding: `blk_opf_t`, `enum req_op`, request flag bits, `REQ_*` masks, `REQ_OP_MASK`, `REQ_OP_BITS`, and `REQ_FLAG_BITS`.
- Helpers: `blk_path_error()`, `bio_inline_vecs()`, `bio_op()`, `op_is_write()`, `op_is_flush()`, `op_is_sync()`, `op_is_discard()`, `op_is_zone_mgmt()`, and `op_stat_group()`.

## Control Flow
Bios carry an operation in the low bits of `bi_opf` and common flags in the remaining bits. Inline helpers decode those bits to determine direction, sync behavior, discard handling, zone management, and stats grouping. `blk_path_error()` classifies statuses into retryable path failures versus errors that failover is unlikely to fix.

## Dependencies
The header includes `linux/types.h`, `linux/bvec.h`, `linux/device.h`, `linux/ktime.h`, and `linux/rw_hint.h`, and forward-declares several block, cgroup, integrity, and page-cache types. Optional fields depend on `CONFIG_BLK_CGROUP`, `CONFIG_BLK_INLINE_ENCRYPTION`, `CONFIG_BLK_DEV_INTEGRITY`, and related options.

## Integration Points
Every other block header in this work item consumes these definitions. `blkdev.h` extends `block_device` and queue concepts, `blk-mq.h` turns bios into requests, `blk-crypto.h` attaches crypto contexts, `blk-integrity.h` attaches metadata payloads, and `blktrace_api.h` formats request operations.

## Risks
The operation encoding assumes 8 low bits for operation and 24 bits for flags; adding flags or operations requires preserving this layout. `struct bio` reset boundaries depend on `BIO_RESET_BYTES`, so new fields must be placed deliberately. Optional fields change structure layout across configurations, and misuse of status classes can break retry/failover behavior.

## Test/Build Signals
Build across block configuration matrices, especially cgroup, crypto, and integrity combinations. Runtime signals include correct bio completion status, stable operation classification in tracing/stats, no bio lifetime leaks, and no layout-related failures in clone/reset paths.
