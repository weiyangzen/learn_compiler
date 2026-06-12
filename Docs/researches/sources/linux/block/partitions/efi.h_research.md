# Research: sources/linux/block/partitions/efi.h

## Purpose
This header defines the GPT and protective-MBR on-disk structures plus well-known partition-type GUID constants used by the EFI partition parser.

## Important APIs/Data Structures
- Macro constants define GPT and PMBR signatures, the primary header LBA, GPT validity return codes, and several important type GUIDs such as `PARTITION_SYSTEM_GUID`, `PARTITION_BASIC_DATA_GUID`, `PARTITION_LINUX_RAID_GUID`, `PARTITION_LINUX_SWAP_GUID`, and `PARTITION_LINUX_LVM_GUID`.
- `gpt_header` models the GPT header fields including LBAs, disk GUID, entry-array location, and CRCs.
- `gpt_entry` models one partition entry with type GUID, unique GUID, start/end LBAs, attributes, and UTF-16 name.
- `gpt_mbr_record` and `legacy_mbr` model the protective/hybrid MBR used alongside GPT.

## Control Flow
- There is no executable flow in the header. The structs and macros are consumed by `efi.c` for validation, CRC computation, GUID comparison, and metadata extraction.

## Dependencies
- Includes generic kernel type, GUID, string, and packing support headers.
- Assumes little-endian on-disk encoding and exact struct packing.

## Integration Points
- Consumed directly by `sources/linux/block/partitions/efi.c`.
- GUID constants influence downstream behavior, such as marking Linux RAID partitions in the generic partition core.

## Risks
- Layout correctness is critical. Any field-width or packing drift would invalidate CRC checks or misread partition extents.
- The GUID constants are part of format compatibility; accidental edits would change semantic interpretation of partitions.

## Test/Build Signals
- Build validation is mostly structural, ensuring the declarations and includes remain usable by `efi.c`.
- Runtime confidence comes from `efi.c` successfully parsing GPT headers and entries with these exact layouts and constants.
