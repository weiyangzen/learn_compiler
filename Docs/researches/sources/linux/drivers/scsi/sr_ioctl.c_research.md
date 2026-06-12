# Research: sources/linux/drivers/scsi/sr_ioctl.c

## Purpose
This file implements the generic cdrom ioctl and packet-command helpers for the SCSI CD-ROM driver. It builds SCSI packet commands for TOC reads, audio playback, tray movement, door locking, drive and disk status, speed selection, catalog number reads, raw sector reads, and optional XA detection.

## Important APIs/data structures
The main exported function is `sr_do_ioctl()`, which executes a `struct packet_command` against a `Scsi_CD`. Other exported helpers are `sr_tray_move()`, `sr_lock_door()`, `sr_drive_status()`, `sr_disk_status()`, `sr_get_last_session()`, `sr_get_mcn()`, `sr_reset()`, `sr_select_speed()`, `sr_audio_ioctl()`, and `sr_is_xa()`.

Internal helpers include `sr_read_tochdr()`, `sr_read_tocentry()`, `sr_play_trkind()`, `sr_fake_playtrkind()`, `sr_read_cd()`, and `sr_read_sector()`. The `xa_test` module parameter gates raw-sector probing because some drives have firmware bugs.

## Control flow
Most operations allocate or initialize a `struct packet_command`, fill the MMC/SCSI command bytes, buffer, length, direction, timeout, and quiet flag, and call `sr_do_ioctl()`. `sr_do_ioctl()` blocks while the SCSI device is in error recovery, executes the command with `scsi_execute_cmd()`, interprets check-condition sense, retries UNIT_ATTENTION and becoming-ready states, maps unsupported operation codes to `-EDRIVE_CANT_DO_THIS`, and stores the result in `cgc->stat`.

Audio track-index playback first tries PLAYAUDIO_TI and falls back to a TOC-based PLAY_AUDIO_MSF translation for ATAPI-style devices. Disk status reads the TOC and scans tracks for data tracks, then combines that with XA state. Raw sector reads prefer READ_CD when supported, otherwise temporarily change drive block length with `sr_set_blocklength()`, issue READ_10, and restore 2048-byte sectors.

## Dependencies
The file depends on Linux cdrom ioctl structures, block definitions, user access, allocation, sleep/delay APIs, and SCSI command execution, sense, host, ioctl, and cmnd headers. It includes `sr.h` for `Scsi_CD`, timeouts, logging, and vendor helper prototypes.

## Integration points
`sr.c` exposes these functions through `sr_dops` to the generic cdrom layer and through `sr_packet()` for generic packet commands. `sr_vendor.c` calls back into `sr_do_ioctl()` and `sr_disk_status()` for multisession and XA probing. `sr_read_sector()` integrates with `sr_set_blocklength()` to support non-2048-byte sector reads.

## Risks
`sr_do_ioctl()` performs its own retry policy to preserve specific error codes; changes can alter user-visible ioctl semantics. Some drives hang or enter bad firmware states on raw sector/XA tests, so `xa_test` is disabled by default. Raw-sector fallback changes device block length and must restore it, or later block I/O can use the wrong sector size. Sense interpretation maps only selected cases and returns generic `-EIO` for many failures.

## Test/build signals
Build signals include successful linkage with `sr.c` and `sr_vendor.c` and availability of cdrom packet constants. Runtime validation should cover TOC reads, track playback fallback, tray eject/close, door lock/unlock, drive status for no media/becoming ready/tray open, media catalog number reads, speed selection, generic packet error mapping, and XA detection only when explicitly enabled.
