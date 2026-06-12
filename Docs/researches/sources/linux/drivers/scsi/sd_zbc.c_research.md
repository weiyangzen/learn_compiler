# Research: sources/linux/drivers/scsi/sd_zbc.c

## Purpose

This file implements SCSI Zoned Block Commands support for the SCSI disk driver. It validates host-managed ZBC devices, translates block-layer zone operations to SCSI ZBC commands, reports zones to the block layer, and updates disk queue limits for zoned devices.

## Important APIs/data structures

- `sd_zbc_read_zones()` reads ZBC characteristics and capacity before the gendisk capacity is committed.
- `sd_zbc_revalidate_zones()` revalidates block-layer zone metadata after capacity is set.
- `sd_zbc_report_zones()` implements the block device `.report_zones` callback.
- `sd_zbc_setup_zone_mgmt_cmnd()` builds ZBC OUT commands for reset, open, close, and finish zone operations.
- `sd_zbc_complete()` handles completion policy for ZBC commands.
- Internal helpers parse REPORT ZONES descriptors into `struct blk_zone`, allocate report buffers, validate zoned characteristics, check capacity, and print zone summaries.

## Control flow

`sd_zbc_read_zones()` runs during `sd_revalidate_disk()` for `TYPE_ZBC` devices. It marks the queue as zoned, forces READ/WRITE/SYNC(16), checks VPD page B6 for zoned characteristics and unconstrained reads, issues REPORT ZONES to verify capacity and zone size, records early zone info, and sets zoned queue limits.

After capacity is set, `sd_zbc_revalidate_zones()` compares early and committed zone info and calls `blk_revalidate_disk_zones()` when needed. User zone reports call `sd_zbc_report_zones()`, which allocates a bounded buffer, repeatedly issues partial REPORT ZONES commands, validates contiguous zone layout, skips valid gap zones when constant starting-LBA granularity is available, and calls `disk_report_zone()` for each converted descriptor.

Zone management requests from `sd_init_command()` call `sd_zbc_setup_zone_mgmt_cmnd()`. It validates device type, media-change state, and zone alignment, then creates a 16-byte ZBC OUT CDB with the requested operation and optional all-zones bit.

## Dependencies

The file depends on block zoned APIs (`blk_revalidate_disk_zones`, `disk_report_zone`, queue zoned limits), vmalloc/kvmalloc allocation helpers, unaligned big-endian accessors, SCSI command execution, and `sd.h` conversion/logging helpers. It defines tracepoints by including `sd_trace.h` with `CREATE_TRACE_POINTS`.

## Integration points

`sd.c` calls ZBC helpers from disk revalidation, request setup, completion, and block-device operations. The block layer consumes the resulting zoned queue limits and calls `.report_zones`. Userspace sees this through zoned block device ioctls and sysfs queue limits.

## Risks

The block layer requires zone sizes and write granularity that fit its constraints. This code rejects constrained-read host-managed devices, non-power-of-two zone sizes, invalid capacity reports, invalid starting-LBA granularity, and gap zones without constant offsets. REPORT ZONES buffer sizing must honor HBA segment and hardware-sector limits because the command is not split. Capacity can be changed based on REPORT ZONES `max_lba`, so incorrect device data can zero or alter the disk size.

## Test/build signals

Build signals require `CONFIG_BLK_DEV_ZONED` support and successful tracepoint generation. Runtime signals include host-managed ZBC attach logs, queue `BLK_FEAT_ZONED`, correct `chunk_sectors`, successful `blk_revalidate_disk_zones()`, valid `report_zones` output, rejected unaligned zone management requests, and quiet handling of INVALID FIELD IN CDB when a management command targets a conventional zone.
