# Research: sources/linux/include/uapi/linux/adfs_fs.h

## Purpose
`adfs_fs.h` defines the userspace-visible on-disk disc record layout and offsets for the Acorn Disc Filing System. It supports tools that inspect ADFS media metadata.

## Important APIs/Data Structures
`struct adfs_discrecord` describes log2 sector size, sectors per track, heads, density, id length, log2 bytes per map bit, root object id, disc size, disc id, disc name, disc type, and share size. Constants `ADFS_DISCRECORD`, `ADFS_DR_OFFSET`, `ADFS_DR_SIZE`, and `ADFS_DR_SIZE_BITS` identify where the record is found and its size.

## Control Flow
ADFS-aware tools read the disc record at the specified offset, parse fixed-size fields, then use the geometry and root metadata to locate filesystem structures.

## Dependencies
The file depends on `linux/types.h` for fixed-width UAPI integer types.

## Integration Points
It integrates filesystem utilities and the kernel ADFS implementation with the documented on-disk metadata layout.

## Risks
The packed media format is small and historical; callers must not assume host endianness or expanded names beyond the fixed fields. Corrupt media can provide invalid geometry.

## Test/Build Signals
Signals include UAPI compilation, structure-size checks against `ADFS_DR_SIZE`, and parser tests using known ADFS images.
