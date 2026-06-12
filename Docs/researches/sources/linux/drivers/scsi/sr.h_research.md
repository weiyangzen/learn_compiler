# Research: sources/linux/drivers/scsi/sr.h

## Purpose
This header defines the shared private state and cross-file function prototypes for the Linux SCSI CD-ROM driver. It is the contract between `sr.c`, `sr_ioctl.c`, and `sr_vendor.c`, and it bridges the SCSI device, block disk, and generic cdrom subsystems.

## Important APIs/data structures
`Scsi_CD` is the central per-drive structure. It stores capacity, the owning `struct scsi_device`, vendor classification, multisession offset, support and media flags, READ_CD capability flags, GET_EVENT/TUR mismatch tracking, `struct cdrom_device_info`, a mutex, and the associated `gendisk`.

Constants include `MAX_RETRIES`, `SR_TIMEOUT`, and `IOCTL_TIMEOUT`. The header declares the ioctl/media helpers implemented in `sr_ioctl.c`, the vendor helpers implemented in `sr_vendor.c`, and the `sr_printk()` logging macro.

## Control flow
The header itself has no executable flow, but it defines the state passed through the driver. `sr.c` allocates and initializes `Scsi_CD` during probe, assigns it to `cdrom_device_info.handle` and `gendisk.private_data`, and then calls helpers from the other source files for packet commands, media status, audio control, XA detection, vendor setup, multisession checks, and block-length changes.

## Dependencies
The header includes `<linux/mutex.h>` and forward-declares `struct scsi_device`. It depends on declarations for `struct cdrom_device_info`, `struct cdrom_multisession`, `struct cdrom_mcn`, `struct packet_command`, and `struct gendisk` being available to users through their existing includes.

## Integration points
`Scsi_CD` integrates SCSI midlayer state (`device` and sense/command helpers), block state (`disk` and capacity), and generic cdrom state (`cdi`). The prototypes allow `sr.c` to register generic cdrom operations while keeping detailed ioctl and vendor-specific command construction in separate compilation units.

## Risks
Several state bits are updated from media-event, open, ioctl, and revalidation paths, so callers must use the owning locks and block-layer exclusion assumptions consistently. The vendor and READ_CD flags drive command selection; stale or incorrect values can trigger unsupported commands or hide capabilities. Capacity and sector-size state must stay synchronized with the gendisk and SCSI device.

## Test/build signals
Build signals include all three sr translation units agreeing on `Scsi_CD` layout and helper prototypes. Runtime signals include successful probe of TYPE_ROM/TYPE_WORM devices, correct media-change tracking, functional generic cdrom ioctls, correct multisession offsets, and block I/O using the sector size discovered by `sr.c`.
