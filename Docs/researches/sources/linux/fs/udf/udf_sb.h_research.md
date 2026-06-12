# Research: sources/linux/fs/udf/udf_sb.h

## Purpose
`udf_sb.h` defines UDF in-memory superblock state, feature flags, partition-map types, partition flags, metadata/sparing/VAT state, and helpers for accessing and manipulating UDF superblock flags.

## Important APIs/Data Structures
- UDF revision constants `UDF_MAX_READ_VERSION` and `UDF_MAX_WRITE_VERSION` gate mount/write compatibility.
- `UDF_FLAG_*` bits describe mount options, feature support, inconsistent state, and read-write incompatibility.
- `struct udf_meta_data`, `struct udf_sparing_data`, and `struct udf_virtual_data` hold type-specific partition-map state.
- `struct udf_bitmap` holds unallocated-space bitmap buffers.
- `struct udf_part_map` models one logical partition map, including allocation space, physical root/length, type-specific data, and an optional translation function.
- `struct udf_sb_info` stores all per-superblock UDF state.
- `UDF_SB()`, `UDF_QUERY_FLAG()`, `UDF_SET_FLAG()`, and `UDF_CLEAR_FLAG()` are the main access helpers.

## Control Flow
This header only provides inline flag accessors. Runtime behavior is implemented by consumers such as `super.c`, `partition.c`, and allocation code.

## Dependencies
It depends on Linux mutex, bitops, magic constants, inodes, buffer heads, NLS tables, credentials, and UDF descriptor types pulled in by including files.

## Integration Points
`super.c` allocates, fills, and frees `struct udf_sb_info`. `partition.c` dispatches through `udf_part_map.s_partition_func`. `namei.c` uses LVID and flag state for hidden/deleted entries and counters. `unicode.c` uses `s_nls_map`. All UDF modules use the flag helpers to adapt behavior to mount options and media revisions.

## Risks
Flag meanings are shared across many files; changing a bit value or default can change mount, allocation, namespace, or write behavior. Partition-map unions require correct interpretation by `s_partition_type`. `s_lvid_dirty` is protected by `s_alloc_mutex`; callers must preserve that discipline.

## Test/Build Signals
Build coverage comes from all UDF compilation units including this header. Runtime signals include mount-option reporting, read-write compatibility decisions, partition translation behavior, and LVID dirty handling during sync and unmount.

