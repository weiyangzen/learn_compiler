# Research: sources/linux/fs/ntfs/layout.h

## Purpose

`layout.h` defines the NTFS on-disk format structures, constants, magic values, attribute type codes, file-reference helpers, index records, security descriptors, reparse points, extended attributes, and related packed layouts. It is the canonical disk-format contract used by the NTFS driver when parsing or constructing filesystem metadata.

The header intentionally contains little executable logic. Its correctness depends on byte-for-byte structure layout, endianness annotations, magic constants, and `static_assert` size checks.

## Important APIs/Data Structures

- Boot and generic record structures:
  - `magicNTFS`
  - `struct bios_parameter_block`
  - `struct ntfs_boot_sector`
  - `struct ntfs_record`
  - magic constants for `FILE`, `INDX`, `HOLE`, `RSTR`, `RCRD`, `CHKD`, `BAAD`, and empty records
  - `ntfs_is_magic*()` and specialized magic predicates
- MFT and file-reference definitions:
  - system file numbers from `FILE_MFT` through `FILE_first_user`
  - MFT record flags
  - MFT reference packing/unpacking macros such as `MK_MREF`, `MREF_LE`, and `MSEQNO_LE`
  - `struct mft_record` and `struct mft_record_old`
- Attribute layout:
  - attribute type enum from `AT_STANDARD_INFORMATION` through `AT_END`
  - collation rules
  - attribute definition flags and `struct attr_def`
  - non-resident attribute flags and resident attribute flags
  - `struct attr_record`
  - `struct standard_information`
  - `struct attr_list_entry`
- Name, object, security, and volume metadata:
  - `MAXIMUM_FILE_NAME_LENGTH`
  - namespace enum and `struct file_name_attr`
  - `struct guid` and `struct object_id_attr`
  - SID/ACE/ACL/security descriptor constants and structures
  - security index keys `sii_index_key` and `sdh_index_key`
  - volume flags and `struct volume_information`
- Indexing and directory structures:
  - `struct index_header`
  - `struct index_root`
  - `struct index_block`
  - index entry flags, `struct index_entry_header`, and `struct index_entry`
  - reparse and quota index-related structures
- Miscellaneous payload layouts:
  - `struct reparse_point`
  - `struct ea_information`
  - EA flags and `struct ea_attr`

## Control Flow

The header has no substantial runtime flow, but it drives parser flow in consumers:

1. Consumers read an on-disk block into memory.
2. Magic helpers validate the record kind.
3. Packed structures interpret the fixed header.
4. Offset and length fields locate variable-sized trailing data such as attributes, names, mapping pairs, index entries, ACLs, or EA names/values.
5. Little-endian fields are converted before arithmetic or comparisons.
6. Size asserts guard the fixed layout expected by disk-format parsers.

## Dependencies

- Includes `<linux/types.h>`, `<linux/bitops.h>`, `<linux/list.h>`, and `<asm/byteorder.h>`.
- Relies on Linux endian typedefs such as `__le16`, `__le32`, and `__le64`.
- Uses `__packed`, `static_assert`, and CPU-endian conversion macros.
- Its definitions are used by other files in this work item:
  - `logfile.h` includes it for restart/log structures and magic checks.
  - `inode.h` stores attribute type and file flags that match constants here.
  - `iomap.c` uses attribute records and system file constants through included NTFS headers.

## Integration Points

- MFT code uses `struct mft_record`, attribute type constants, file-reference macros, and attribute records to parse file metadata.
- Attribute lookup and I/O use `struct attr_record`, resident/non-resident unions, attribute-list entries, and compression/sparse flags.
- Directory/index code uses index root, index block, index entry, collation, and filename layouts.
- Logfile code uses magic values (`RSTR`, `RCRD`, `CHKD`, empty) and the generic MST record header conventions.
- Security and quota code use SID, ACL, security descriptor, and index-key layouts.
- Mount code uses boot sector, BPB, system file numbers, and volume information.

## Risks

- Any structure packing, size, or offset mistake can corrupt parsing of on-disk NTFS metadata.
- Many fields are little-endian; using raw values in arithmetic or comparisons can silently fail on big-endian systems.
- Several structures contain variable-length data after fixed headers. Consumers must validate offsets and lengths before dereferencing.
- MFT references combine a 48-bit record number and 16-bit sequence number; stale-reference checks depend on preserving both components.
- The header documents many format variants. Consumers must distinguish old/new MFT records, NTFS version-specific fields, and optional fields such as compressed size.
- Magic predicates compare fixed little-endian constants; passing unaligned or unchecked pointers can still be unsafe in callers.

## Test/Build Signals

- Compile-time `static_assert` checks for boot-sector and MFT header sizes are primary build signals.
- Sparse/endian checking can flag misuse of little-endian fields.
- Runtime coverage should include mounting volumes with standard system files, parsing MFT records, attribute lists, resident and non-resident attributes, directories/indexes, security descriptors, reparse points, EAs, and logfile restart pages.
- Disk-image compatibility tests across NTFS versions are valuable because this header encodes long-lived on-disk contracts.
