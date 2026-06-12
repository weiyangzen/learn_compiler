# Research: sources/linux/drivers/scsi/sr.c

## Purpose
This file implements the core Linux SCSI CD-ROM block driver. It registers the `sr` SCSI driver, attaches TYPE_ROM and TYPE_WORM devices as removable `gendisk` instances, translates block read/write requests into SCSI READ_10/WRITE_10 commands, integrates with the generic cdrom layer, handles media events, probes capabilities and sector size, and tears devices down.

## Important APIs/data structures
The central state is `struct scsi_cd` from `sr.h`. `sr_template` is the SCSI driver contract with `.probe`, `.remove`, `.init_command`, and `.done`. `sr_dops` is the generic cdrom operation table, delegating tray, lock, status, packet, audio, speed, reset, and MCN/multisession operations to this file or `sr_ioctl.c`.

Important functions include `sr_probe()`, `sr_remove()`, `sr_init_command()`, `sr_done()`, `sr_revalidate_disk()`, `get_sectorsize()`, `get_capabilities()`, `sr_check_events()`, `sr_get_events()`, block-device operations (`sr_block_open()`, `sr_block_release()`, `sr_block_ioctl()`, `sr_block_check_events()`), `sr_packet()`, and `sr_read_cdda_bpc()`.

## Control flow
Module initialization registers the SCSI CD-ROM block major and then registers `sr_template` with the SCSI core. Probe accepts only ROM/WORM devices, allocates `Scsi_CD` and a blk-mq disk for the device request queue, assigns a minor, initializes cdrom metadata and default capacity, probes capabilities, runs vendor initialization, registers with the cdrom layer, initializes runtime PM, revalidates media, and adds the disk.

Block I/O enters through the SCSI driver `.init_command`. `sr_init_command()` allocates scatter-gather tables, rejects offline or changed-media devices, validates the sector size, chooses READ_10 or WRITE_10, verifies transfer alignment, converts 512-byte block-layer positions into device-sector LBAs, clamps command length to 0xffff sectors, and sets timeout/retry/underflow fields. Completion enters `sr_done()`, which computes good bytes for success, recovered errors, and partial medium/overflow/illegal-request conditions, possibly shrinking disk capacity near end-of-media errors.

Media-event handling combines GET_EVENT_STATUS_NOTIFICATION with TEST_UNIT_READY. `sr_check_events()` suppresses unreliable GET_EVENT media-change reports after repeated disagreement with TUR. Revalidation tests readiness, runs vendor multisession checks, updates sector size, marks the queue rotational, and commits queue limits. Removal deletes the disk and releases the final disk reference.

## Dependencies
The file depends on the Linux block layer, blk-mq, runtime PM, generic cdrom subsystem, SCSI midlayer, SCSI command execution helpers, sense parsing, unaligned accessors, and user-copy support for CDDA reads. It includes `sr.h` for shared state and helper prototypes and `scsi_logging.h` for SCSI logging.

## Integration points
The SCSI core calls `sr_probe()`, `sr_remove()`, `sr_init_command()`, and `sr_done()`. The block layer calls `sr_bdops` methods for open, release, ioctl, events, and disk free. The generic cdrom layer calls `sr_dops` methods, many of which are implemented in `sr_ioctl.c`. `sr_vendor_init()` and `sr_cd_check()` integrate vendor-specific multisession behavior from `sr_vendor.c`.

## Risks
The driver must keep capacity in 512-byte sectors while SCSI devices may expose 512-, 1024-, or 2048-byte sectors. Incorrect alignment checks or sector conversions can corrupt request LBAs. Media-change handling balances broken GET_EVENT devices against TUR polling that can hang some drives. `sr_done()` interprets sense bytes directly for partial completion, so malformed sense data can affect reported good bytes or capacity shrinkage.

## Test/build signals
Build signals include successful compilation with block, cdrom, and SCSI APIs and correct module aliases for SCSI CD-ROM devices. Runtime validation should cover probe/remove, media insertion/ejection, open/revalidate, READ_10/WRITE_10 command formation for supported sector sizes, ioctl fallback to SCSI generic commands, CDDA reads through READ_CD, runtime suspend refusal while media is present, and media-event behavior on devices with reliable and unreliable GET_EVENT support.
