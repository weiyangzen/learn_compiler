# Research: sources/linux/include/uapi/linux/cdrom.h

## Purpose
This header defines the Linux uniform CD-ROM/DVD UAPI: ioctl numbers, audio and TOC structures, sector/address constants, drive capability/status flags, generic packet commands, DVD structure/authentication payloads, SCSI sense layout, and writable media feature descriptors.

## Important APIs/data structures
Major ioctl constants include CD audio/control commands (`CDROMPLAYMSF`, `CDROMREADTOCHDR`, `CDROMEJECT`, `CDROMSUBCHNL`), uniform driver controls (`CDROM_SET_OPTIONS`, `CDROM_DRIVE_STATUS`, `CDROM_GET_CAPABILITY`), DVD ioctls (`DVD_READ_STRUCT`, `DVD_WRITE_STRUCT`, `DVD_AUTH`), generic packet command ioctl (`CDROM_SEND_PACKET`), writable-media queries, and timed media change. Important structures include `cdrom_msf0`, `cdrom_addr`, `cdrom_msf`, `cdrom_ti`, `cdrom_tochdr`, `cdrom_volctrl`, `cdrom_subchnl`, `cdrom_tocentry`, `cdrom_read`, `cdrom_read_audio`, `cdrom_multisession`, `cdrom_mcn`, `cdrom_blk`, `cdrom_generic_command`, and `cdrom_timed_media_change_info`. DVD/auth structs and unions include `dvd_struct`, `dvd_authinfo`, layer/copyright/disckey/BCA/manufacturing records, key/challenge records, and RPC state. The file also defines many MMC packet opcodes, mode page codes, sector sizes, capability/status flags, and feature descriptors.

## Control flow
Applications open a CD/DVD device, preferably nonblocking as documented, and issue ioctls with the matching payload. Generic packet commands carry a 12-byte command, optional data buffer, sense pointer, direction, timeout, and status. DVD authentication progresses through typed challenge/key state structures.

## Dependencies
It includes `linux/types.h` and `asm/byteorder.h`, using endian-specific bitfield layouts and big-endian integer annotations for MMC feature data.

## Integration points
The header is used by media players, disc-burning tools, mount helpers, hardware probes, and SCSI/ATAPI CD-ROM drivers. It bridges legacy CD audio commands, the uniform CD-ROM layer, and MMC/DVD packet command handling.

## Risks
The ABI contains pointer fields, endian-dependent bitfields, legacy ioctl conflicts, and hardware-specific behavior. Some commands are obsolete or driver-specific but retained for compatibility. DVD authentication and generic packet commands can fail in device-specific ways; writable media descriptors require byteorder-safe parsing.

## Test/build signals
Build checks should compile media utilities across endian configurations. Runtime smoke tests include nonblocking open, drive/disc status, capability query, TOC read, benign packet commands such as inquiry/read capacity, and media-change timestamp checks. DVD/auth and write-related tests require suitable media and hardware.
