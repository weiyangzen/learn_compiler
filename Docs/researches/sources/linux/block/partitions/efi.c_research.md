# Research: sources/linux/block/partitions/efi.c

## Purpose
This file parses EFI GPT partition tables. It validates the protective or hybrid MBR, reads and CRC-checks primary and alternate GPT headers plus entry arrays, compares the two headers for consistency, and publishes GPT partitions with UUID and volume-name metadata.

## Important APIs/Data Structures
- The main exported probe is `efi_partition()`.
- Validation helpers include `is_pmbr_valid()`, `is_gpt_valid()`, `is_pte_valid()`, `compare_gpts()`, and `find_valid_gpt()`.
- `read_lba()`, `alloc_read_gpt_header()`, and `alloc_read_gpt_entries()` abstract LBA-based reads over `read_part_sector()`.
- `utf16_le_to_7bit()` converts GPT partition labels into the limited `partition_meta_info.volname` field.
- The parser consumes `gpt_header`, `gpt_entry`, and `legacy_mbr` definitions from `efi.h`.

## Control Flow
- Optional boot argument `gpt` sets `force_gpt`, allowing the parser to use alternate GPT information even when PMBR checks would normally fail.
- `find_valid_gpt()` optionally validates the PMBR, then reads the primary GPT and, if possible, the alternate GPT at the recorded or driver-supplied location.
- `is_gpt_valid()` checks signature, header size, CRC, self-LBA, usable-LBA bounds, entry size, table-size sanity, and entry-array CRC.
- `compare_gpts()` logs mismatches between primary and alternate headers but does not stop parsing if one valid header exists.
- `efi_partition()` iterates valid entries, publishes extents with logical-block-size scaling, marks Linux RAID GUIDs with `ADDPART_FLAG_RAID`, and fills partition UUID and volume label metadata.

## Dependencies
- Depends on CRC32, GUID helpers from `<linux/efi.h>`, math helpers, and the generic partition-core sector-reading interface.
- Uses queue logical-block size because GPT LBAs may be larger than 512-byte sectors.

## Integration Points
- Probed before MSDOS in `core.c` because GPT disks contain a protective MBR that would otherwise be misclaimed.
- Populates partition metadata consumed by `partitions/core.c` for uevents like `PARTUUID` and `PARTNAME`.
- Cooperates with drivers that can report an `alternative_gpt_sector()` through `disk->fops`.

## Risks
- GPT parsing is integrity-heavy; wrong CRC handling, LBA scaling, or alternate-header fallback would produce silent partition loss or misplacement.
- The permissive `force_gpt` path is valuable for recovery but increases the chance of trusting damaged media.
- UTF-16 labels are naively converted to printable 7-bit ASCII, so non-ASCII names are lossy by design.

## Test/Build Signals
- High-value tests include valid GPTs with matching headers, invalid primary but valid alternate headers, hybrid MBR detection, large logical block sizes, RAID GUID propagation, and damaged CRC cases.
- Build success depends on `CRC32` selection and GUID helper availability.
