# Research: sources/linux/include/linux/msdos_partition.h

## Purpose
`msdos_partition.h` defines the on-disk MBR partition entry layout, boot-sector signature, and known system indicator values.

## Important APIs/Data Structures
It defines `MSDOS_LABEL_MAGIC`, packed `struct msdos_partition` fields for status, CHS start/end, system indicator, starting sector, and size, plus `enum msdos_sys_ind` values for empty, extended, DM6, EZ-Drive, Linux, Linux RAID, Linux LVM, and FreeBSD partition types.

## Control Flow
Partition parsing code reads four 16-byte MBR entries, checks the label magic, interprets system indicators, follows extended partition chains, and exposes partition metadata.

## Dependencies
No includes are required in this header; it uses fixed-width integer typedefs expected from the including context.

## Integration Points
Used by block partition parsers and code that recognizes Linux/extended/foreign MBR partition types.

## Risks
This structure maps disk bytes directly; padding or endian assumptions would corrupt parsing. System indicator values are legacy ABI and should not be casually repurposed.

## Test/Build Signals
Build signals include partition parser compilation. Runtime signals include MBR disk scan tests, extended partition discovery, and correct recognition of Linux RAID/LVM IDs.
