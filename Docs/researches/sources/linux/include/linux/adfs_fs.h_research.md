# Research: sources/linux/include/linux/adfs_fs.h

## Purpose
This header adds a kernel helper for Acorn Disc Filing System boot-block checksum validation while including the UAPI ADFS definitions.

## Important APIs/Data Structures
The sole helper is `adfs_checkbblk(unsigned char *ptr)`, which computes the boot block checksum over a 512-byte sector and compares it to byte 511.

## Control Flow
The function walks backward from byte 510 to byte 0, folding carries into an 8-bit accumulator, then returns nonzero when the calculated byte does not match the stored checksum.

## Dependencies
It depends on `uapi/linux/adfs_fs.h` for shared filesystem structures.

## Integration Points
ADFS filesystem mounting or validation code uses this helper when checking boot blocks.

## Risks
A sector of all zeroes can appear checksum-valid, so callers must also validate disk size and surrounding metadata as noted in the source comment.

## Test/Build Signals
Filesystem tests should cover valid checksum sectors, invalid checksum sectors, and all-zero sectors rejected by higher-level validation.
