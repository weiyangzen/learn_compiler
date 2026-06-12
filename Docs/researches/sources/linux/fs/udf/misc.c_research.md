# Research: sources/linux/fs/udf/misc.c

## Purpose
`misc.c` provides shared UDF utility routines for extended attributes and tagged descriptor integrity. It is a low-level support file used by inode, directory, superblock, partition, and truncate paths whenever UDF on-disk descriptors need to be created, read, or revalidated.

## Important APIs/Data Structures
- `udf_add_extendedattr()` inserts an extended attribute into the in-inode `UDF_I(inode)->i_data` area, grows `i_lenEAttr`, shifts allocation descriptors when needed, and creates an `extendedAttrHeaderDesc` if the inode did not already have one.
- `udf_get_extendedattr()` scans the extended attribute area by `genericFormat.attrLength`, matching `attrType` and `attrSubtype` while defending against undersized or overflowing entries.
- `udf_read_tagged()` reads a block with `sb_bread()` and validates the leading `struct tag` location, checksum, descriptor version, CRC length, and descriptor CRC.
- `udf_read_ptagged()` maps a logical block address through `udf_get_lb_pblock()` before delegating to `udf_read_tagged()`.
- `udf_update_tag()`, `udf_new_tag()`, and `udf_tag_checksum()` centralize descriptor CRC and tag checksum generation.

## Control Flow
Extended attribute insertion computes remaining file-entry space from block size, file-entry allocation offset, and allocation descriptor length. If there is room, it optionally shifts allocation descriptors and existing attribute regions, fixes EA header section offsets, rewrites the EA header checksum/CRC, and returns a pointer to the new attribute slot.

Tagged descriptor reads reject invalid block numbers, failed I/O, location mismatches, tag checksum mismatch, unsupported descriptor versions, oversized CRC spans, and CRC mismatch. Successful reads return a live `buffer_head` that the caller must release.

## Dependencies
This file depends on UDF inode-private state from `udf_i.h`, superblock flags and serial number from `udf_sb.h`, ECMA/UDF descriptor layouts from `udfdecl.h`, Linux buffer-head I/O, and `crc_itu_t()`.

## Integration Points
Superblock mount code uses `udf_read_tagged()` and `udf_new_tag()` for descriptor sequence processing and LVID updates. Directory code uses `udf_new_tag()` for file identifier descriptors. Partition and truncate code use `udf_update_tag()` for sparing tables and allocation extension descriptors. Inode code uses the extended attribute helpers to parse or add UDF inode metadata.

## Risks
EA insertion mutates packed in-inode data, so offset arithmetic must stay synchronized with `udf_file_entry_alloc_offset()`, `i_lenEAttr`, and `i_lenAlloc`. The helper does not implement the TODO for FreeEASpace, so it only relies on available entry slack. Descriptor validation is intentionally strict; corrupted but recoverable media may fail to mount or load descriptors when checksums or locations are wrong.

## Test/Build Signals
Build coverage comes from compiling UDF with the kernel buffer-head and CRC APIs. Runtime signals are `udf_err()` messages for failed block reads, checksum failures, bad descriptor versions, and CRC lengths exceeding block size. Effective tests should mount images with valid and deliberately corrupted descriptor tags and exercise EA add/get paths on both file entries and extended file entries.

