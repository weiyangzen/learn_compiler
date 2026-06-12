# Research: sources/linux/include/scsi/scsicam.h

## Purpose
`scsicam.h` declares legacy SCSI CAM geometry helpers used for BIOS-style disk geometry and partition-table interpretation, especially for `HDIO_GETGEO`-style compatibility.

## Important APIs/Data Structures
- `scsicam_bios_param()` computes BIOS geometry parameters for a disk and capacity.
- `scsi_partsize()` reads partition information to derive geometry.
- `scsi_bios_ptable()` returns a BIOS partition-table buffer for a disk.

## Control Flow
Callers pass a `gendisk` and capacity to derive heads/sectors/cylinders or inspect partition-table data. The actual parsing and geometry selection are implemented elsewhere; this header only exposes the helpers.

## Dependencies
The header forward-declares `struct gendisk` and uses `sector_t` from surrounding kernel includes.

## Integration Points
It is used by SCSI disk or host `bios_param` paths that need to report legacy geometry to ioctl consumers. `scsi_host_template::bios_param` can call these helpers.

## Risks
The API exists for compatibility with legacy BIOS geometry assumptions, so results may not reflect physical device geometry. Callers must provide valid geometry arrays and tolerate partition parsing failure.

## Test/Build Signals
Build signals include SCSI disk/host code referencing the helpers. Runtime signals include correct `HDIO_GETGEO` compatibility output and safe handling of disks without usable partition-table geometry.
