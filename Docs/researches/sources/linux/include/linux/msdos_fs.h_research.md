# Research: sources/linux/include/linux/msdos_fs.h

## Purpose
`msdos_fs.h` wraps FAT/MS-DOS filesystem UAPI definitions and provides a kernel helper for validating FAT media descriptor bytes.

## Important APIs/Data Structures
It includes `uapi/linux/msdos_fs.h` and defines inline `fat_valid_media(u8 media)`, accepting `0xf0` and values from `0xf8` through `0xff`.

## Control Flow
FAT code reads a media descriptor byte from on-disk metadata and calls `fat_valid_media()` to reject invalid values before continuing mount or validation.

## Dependencies
It depends on the UAPI MS-DOS/FAT definitions and kernel `u8` type availability from included headers.

## Integration Points
Used by FAT/MS-DOS/VFAT filesystem code during superblock and media descriptor validation.

## Risks
The helper encodes filesystem format rules; relaxing it can mount invalid media, while tightening it can reject valid FAT images.

## Test/Build Signals
Build signals include FAT filesystem compilation. Runtime signals include mounting FAT images with valid fixed/removable media descriptors and rejecting malformed descriptors.
