# Research: sources/linux/drivers/scsi/scsicam.c

## Purpose

This file provides legacy SCSI CAM BIOS geometry helpers used primarily by `HDIO_GETGEO`. It reads an MSDOS partition table when possible to infer historical cylinder/head/sector geometry and otherwise computes a fallback geometry for SCSI disks.

## Important APIs/data structures

- `scsi_bios_ptable(struct gendisk *dev)` reads the first sector folio and returns a kmalloc copy of the 66-byte partition-table/signature area at offset `0x1be`.
- `scsi_partsize(struct gendisk *disk, sector_t capacity, int geom[3])` parses the four MSDOS primary partition entries and fills `geom` as heads, sectors, cylinders if it can reconcile logical and physical CHS end addresses.
- `scsicam_bios_param(struct gendisk *disk, sector_t capacity, int *ip)` is the exported high-level helper used by SCSI disk geometry callbacks.
- The private `setsize()` helper implements the CAM-derived fallback geometry calculation for capacities below 32 bits.

## Control flow

`scsicam_bios_param()` first calls `scsi_partsize()`. That reads the partition table, verifies the `0xAA55` signature, selects the nonempty partition with the largest cylinder value, decodes its ending CHS fields, compares the physical CHS-derived end with the logical LBA end, and returns the inferred geometry on a match. If inference fails, `scsicam_bios_param()` tries `setsize()` for smaller capacities. If that is unusable or exceeds classic BIOS limits, it chooses broader fallback head/sector values and caps cylinders as needed.

## Dependencies

The code depends on block-device and page-cache access through `gendisk`, `dev->part0->bd_mapping`, and `read_mapping_folio()`. It depends on MSDOS partition entry layout from `linux/msdos_partition.h`, unaligned little-endian helpers, and the exported `scsicam.h` declarations.

## Integration points

`sd.c` calls `scsicam_bios_param()` from `sd_getgeo()` when a host template does not provide its own `bios_param()` method. Other SCSI drivers may use the exported `scsi_bios_ptable()` and `scsi_partsize()` helpers for the same legacy geometry problem.

## Risks

The functionality is intentionally historical and based on partition-table heuristics. It trusts the first sector content enough to infer geometry, so corrupted or unusual partition tables produce fallback values. `scsi_partsize()` casts the copied buffer to `struct msdos_partition`, making correctness depend on the expected packed on-disk layout. Large disks can only receive approximate legacy geometries because the ioctl interface itself is constrained.

## Test/build signals

Build signals are clean exports of `scsi_bios_ptable`, `scsi_partsize`, and `scsicam_bios_param`. Runtime signals include `HDIO_GETGEO` returning host-provided geometry when available, partition-derived values for compatible MSDOS layouts, and fallback values for unpartitioned or GPT-only disks. Edge testing should include empty media, unreadable first sectors, invalid signatures, and capacities exceeding classic CHS limits.
