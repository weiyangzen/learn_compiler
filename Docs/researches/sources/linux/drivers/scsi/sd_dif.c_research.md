# Research: sources/linux/drivers/scsi/sd_dif.c

## Purpose

This file configures block-layer integrity metadata exchange for SCSI disks that support T10 Protection Information through DIF/DIX. It bridges SCSI host protection capabilities and `queue_limits.integrity`.

## Important APIs/data structures

- `sd_dif_config_host(struct scsi_disk *sdkp, struct queue_limits *lim)` is the only function in this file and is called from `sd_config_protection()` in `sd.c`.
- It reads `sdkp->protection_type`, `sdkp->ATO`, and SCSI host DIF/DIX capability helpers.
- It writes `struct blk_integrity` fields inside `lim->integrity`: checksum type, flags, metadata size, PI tuple size, and application tag size.

## Control flow

The function clears the integrity limits, checks whether the host supports DIF and DIX for the disk protection type, and falls back to DIX type 0 if only host-side integrity is available. If DIX is unavailable, it exits without enabling integrity. Otherwise it selects IP or CRC guard handling, marks reference-tag support except for Type 3, sets tuple sizes, marks the device capable when DIF is active, and uses `ATO` to decide whether application tags are exposed. It logs the enabled DIX profile on first scan.

## Dependencies

The file depends on block integrity APIs, T10 PI tuple definitions, SCSI host capability helpers such as `scsi_host_dif_capable()`, `scsi_host_dix_capable()`, and `scsi_host_get_guard()`, and the shared `sd.h` structure definitions.

## Integration points

`sd.c` calls this helper during disk revalidation if `CONFIG_BLK_DEV_INTEGRITY` is enabled. The configured queue limits are committed by the block layer and affect whether bios may carry integrity payloads and what checks/tags are expected during I/O setup in `sd_setup_protect_cmnd()`.

## Risks

Misrepresenting host DIF/DIX capability can expose integrity modes that either the HBA or target cannot process. Application tag exposure depends on the disk ATO bit; enabling tag sizes without ATO would let upper layers use tags the target owns. The fallback to DIX type 0 is useful but means integrity metadata can be host-only even when the disk has no formatted protection type.

## Test/build signals

Build signals include clean compilation with block integrity and T10 PI headers. Runtime signals include first-scan logs for enabled DIX profiles, nonzero queue integrity metadata for capable devices, no integrity exposure when DIX is unavailable, and successful protected read/write paths without guard/reference-tag mismatch errors.
