# Research: sources/linux/include/linux/cdrom.h

## Purpose
Declares the uniform in-kernel CD-ROM driver interface, packet command abstraction, media/changer data structures, and helpers for CD-ROM block-device operations.

## Important APIs/Data Structures
`struct packet_command` describes SCSI/MMC packet commands and buffers. `struct cdrom_device_info` stores device operations, disk, capabilities, options, events, open count, media state, and write profile data. `struct cdrom_device_ops` supplies driver callbacks. Additional structures describe changer status, write parameters, mode select headers, RPC state, and media events.

## Control Flow
Drivers register a `cdrom_device_info` with operation callbacks. Generic CD-ROM code handles open/release/ioctl/events and calls driver callbacks for tray, lock, speed, packet commands, audio, and CDDA operations. Inline helpers convert between LBA and MSF.

## Dependencies
Includes filesystem, list, block device, SCSI common, and CD-ROM UAPI headers.

## Integration Points
Used by block CD/DVD drivers, SCSI/ATAPI command paths, VFS block-device operations, media event handling, and ioctl compatibility with CD-ROM userspace APIs.

## Risks
Bitfield layouts depend on endian bitfield macros. Packet command buffers and direction must match underlying transport. Media state caching can become stale if event handling is wrong.

## Test/Build Signals
Tests should cover registration, open/release, ioctl paths, media change events, packet command mode sense/select, LBA/MSF conversion, and changer slot handling.
