# Research: sources/linux/drivers/scsi/sd.h

## Purpose

This header defines the shared SCSI disk driver state, constants, conversion helpers, logging helpers, and cross-file prototypes used by `sd.c`, `sd_dif.c`, and `sd_zbc.c`.

## Important APIs/data structures

- Constants define major-count and timeout policy (`SD_MAJORS`, `SD_TIMEOUT`, `SD_MOD_TIMEOUT`, `SD_FLUSH_TIMEOUT_MULTIPLIER`, `SD_WRITE_SAME_TIMEOUT`), retry limits, buffer sizes, CDB pool sizes, and driver transfer limits.
- Provisioning and zeroing enums describe discard and write-zeroes implementation modes, including UNMAP, WRITE SAME(10/16), full provisioning, and disabled cases.
- `struct zoned_disk_info` stores zone count and zone size for ZBC devices.
- `struct scsi_disk` stores the per-disk SCSI device pointer, class device, `gendisk`, OPAL device, zoned metadata, open count, capacity, queue-limit inputs, physical block size, media/cache/protection/provisioning flags, and many device capability bits.
- Inline conversion helpers translate between SCSI logical blocks, bytes, and 512-byte sectors.
- Conditional ZBC prototypes become no-op stubs when `CONFIG_BLK_DEV_ZONED` is disabled.

## Control flow

The header has no runtime control flow, but it shapes cross-file behavior. `sd.c` allocates and fills `struct scsi_disk`, uses conversion helpers when building CDBs and queue limits, and calls ZBC/DIF helpers through prototypes declared here. The `CONFIG_BLK_DEV_ZONED` block allows `sd.c` to compile the same call sites whether zoned block support is present or absent.

## Dependencies

The header relies on SCSI command opcodes, SCSI device/command types, block-layer status and zone types, `gendisk`, queue limits, and optional zoned block support. It assumes callers include the broader kernel/SCSI headers needed for these types.

## Integration points

`sd.c` is the main consumer for disk lifecycle, request setup, revalidation, and logging. `sd_dif.c` consumes `struct scsi_disk` protection fields and queue limits. `sd_zbc.c` consumes zoned fields and sector conversion helpers. External integration is indirect through the SCSI disk driver, but `sd_print_sense_hdr()` and `sd_print_result()` are declared here for helper-file diagnostics.

## Risks

`struct scsi_disk` is a dense shared state object; adding or changing fields can affect probe defaults, revalidation, request setup, sysfs reporting, and helper behavior. Sector conversion helpers assume valid power-of-two sector sizes and use shifts based on `ilog2(sdev->sector_size)`. ZBC stubs intentionally return unsupported behavior when the config is disabled, so call sites must tolerate no-op or target-error behavior.

## Test/build signals

Build signals include successful compilation of `sd.c`, `sd_dif.c`, and `sd_zbc.c` with matching prototypes and config-dependent ZBC stubs. Runtime signals are indirect: correct capacity math, aligned requests, queue limits in expected units, and coherent logging prefixes for disks during scan and error handling.
