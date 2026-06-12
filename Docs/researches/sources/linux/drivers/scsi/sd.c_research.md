# Research: sources/linux/drivers/scsi/sd.c

## Purpose

This file is the core Linux SCSI disk (`sd`) driver. It binds SCSI disk-like devices to block `gendisk` instances, translates block requests into SCSI CDBs, discovers capacity and device capabilities, handles completion/error policy, exposes disk sysfs attributes, and manages shutdown, suspend, resume, and persistent reservations.

## Important APIs/data structures

- `struct scsi_disk` is defined in `sd.h` and is the central per-disk state used throughout this file.
- `sd_template` is the `struct scsi_driver` registered with the SCSI midlayer. Its key callbacks are `sd_probe`, `sd_remove`, `sd_shutdown`, `sd_rescan`, `sd_resume`, `sd_init_command`, `sd_uninit_command`, `sd_done`, `sd_eh_action`, and `sd_eh_reset`.
- `sd_fops` is the block-device operation table, including `open`, `release`, `ioctl`, `getgeo`, `check_events`, `report_zones`, `get_unique_id`, `free_disk`, and persistent-reservation operations.
- Request setup helpers include `sd_setup_read_write_cmnd()`, `sd_setup_rw6_cmnd()`, `sd_setup_rw10_cmnd()`, `sd_setup_rw16_cmnd()`, `sd_setup_rw32_cmnd()`, `sd_setup_atomic_cmnd()`, `sd_setup_unmap_cmnd()`, `sd_setup_write_same10_cmnd()`, `sd_setup_write_same16_cmnd()`, `sd_setup_write_zeroes_cmnd()`, and `sd_setup_flush_cmnd()`.
- Discovery helpers include `sd_read_capacity()`, `read_capacity_10()`, `read_capacity_16()`, `sd_read_block_limits()`, `sd_read_block_limits_ext()`, `sd_read_block_characteristics()`, `sd_read_block_provisioning()`, `sd_read_write_same()`, `sd_read_security()`, `sd_read_cpr()`, `sd_read_cache_type()`, and `sd_read_write_protect_flag()`.

## Control flow

`init_sd()` registers the SCSI disk block majors, the `scsi_disk` class, the page mempool used for special payload commands, and the SCSI driver. `sd_probe()` accepts `TYPE_DISK`, `TYPE_ZBC`, `TYPE_MOD`, and `TYPE_RBC` devices, allocates `struct scsi_disk` and a `gendisk`, assigns legacy SCSI disk major/minor numbers, initializes defaults, runs `sd_revalidate_disk()`, initializes runtime PM, registers the disk, and optionally sets up OPAL support.

`sd_revalidate_disk()` is the main capability-discovery path. It spins up media if needed, starts a queue-limits update, reads capacity via READ CAPACITY(10/16), reads VPD and mode pages, configures discard/write-zeroes/write-same, cache/FUA flags, integrity protection, zoned limits, transfer limits, capacity, and concurrent positioning ranges.

I/O enters through `sd_init_command()`, which dispatches by block request operation. Read/write requests allocate SCSI scatter-gather tables, validate online/media/capacity/alignment state, choose READ/WRITE(6/10/16/32), atomic write, FUA, command duration limits, and protection information flags. Discard and write-zeroes use UNMAP or WRITE SAME variants. Zone operations delegate to `sd_zbc_setup_zone_mgmt_cmnd()`.

Completion runs through `sd_done()`. It computes good bytes, normalizes residuals, interprets sense data, disables discard or write-same after invalid opcode/CDB failures, calculates partial completion for medium or protection errors, quiets expected errors, and lets ZBC completion policy adjust zone-management behavior.

## Dependencies

This file depends on the block layer, blk-mq queues, queue limits, persistent reservation block APIs, runtime PM, OPAL, bio integrity, T10 PI, SCSI execution helpers, SCSI VPD storage, SCSI error handling, SCSI ioctl forwarding, and helper files in this subset: `sd.h`, `sd_dif.c`, `sd_zbc.c`, and `scsicam.c`.

## Integration points

The SCSI midlayer calls the driver through `sd_template`; the block layer calls through `sd_fops` and queue request paths. `sd_getgeo()` integrates with host `bios_param()` callbacks or `scsicam_bios_param()`. `sd_config_protection()` integrates with `sd_dif_config_host()` when block integrity is enabled. Zoned devices integrate through `sd_zbc_read_zones()`, `sd_zbc_revalidate_zones()`, `sd_zbc_setup_zone_mgmt_cmnd()`, and `sd_zbc_report_zones()`. Userspace sees `/dev/sd*`, `/sys/class/scsi_disk/*`, disk events for removable media, ioctls, persistent reservation operations, and optional OPAL ioctls.

## Risks

Device quirk handling is broad and easy to regress: READ CAPACITY fallbacks, bogus sector sizes, write-same disabling, discard mode selection, cache/FUA detection, and removable media transitions all handle nonconforming devices. Request setup must keep block-layer sector units, SCSI logical blocks, and device sector sizes aligned. Protection information and atomic writes are gated by host and device capabilities; incorrect queue limits could expose unsupported I/O. Revalidation order matters because capacity, queue limits, and zoned metadata are committed in stages. Suspend/shutdown paths intentionally ignore some device errors so system power transitions can proceed.

## Test/build signals

Build signals include successful registration of `sd_template`, no unresolved references to ZBC/DIF helpers under their configs, and clean compilation with OPAL, integrity, and zoned options enabled or disabled. Runtime signals include disk attach logs, correct `/dev/sd*` naming, capacity and queue-limit updates after rescan, correct read/write/discard/flush/write-zeroes CDB selection, expected sysfs attribute behavior, successful media-change handling for removable devices, persistent reservation command success/error mapping, and cache synchronization/start-stop behavior during suspend, shutdown, and resume.
