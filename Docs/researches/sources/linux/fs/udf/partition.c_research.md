# Research: sources/linux/fs/udf/partition.c

## Purpose
`partition.c` translates UDF logical block addresses into physical device blocks for plain, virtual/VAT, sparable, and metadata partitions. It also updates sparing tables when relocating bad blocks.

## Important APIs/Data Structures
- `udf_get_pblock()` dispatches through `struct udf_part_map.s_partition_func` or falls back to `s_partition_root + block + offset`.
- `udf_get_pblock_virt15()` and `udf_get_pblock_virt20()` translate through the VAT inode.
- `udf_get_pblock_spar15()` maps packet-aligned logical blocks through loaded sparing tables.
- `udf_relocate_blocks()` inserts or reuses sparing-table entries under `s_alloc_mutex`.
- `udf_get_pblock_meta25()` translates metadata partition blocks through metadata or mirror metadata file extents.

## Control Flow
Plain mapping validates the partition index and adds partition root. Virtual mapping checks the VAT entry count, reads the VAT entry either from inline inode data or via `udf_bread()`, rejects recursive mapping back through the same partition, and translates through the VAT inode's real partition.

Sparable mapping packet-aligns the request and searches the first loaded sparing table for an original-location match. Relocation searches the owning partition, finds an existing or free sparing entry, updates all available sparing table copies, refreshes descriptor tags, marks buffers dirty, and returns the remapped block.

Metadata mapping uses `inode_bmap()` on the metadata file and falls back to lazily loading the mirror metadata file if the primary metadata file cannot translate the block.

## Dependencies
This file depends on `udf_sb_info` partition maps, `udf_inode_info` for VAT inline data, inode extent mapping, metadata inode lookup from `super.c`, and tag update helpers from `misc.c`.

## Integration Points
`udf_get_lb_pblock()` in `udfdecl.h` calls into this file for all logical block-address reads. Mount-time logical volume parsing in `super.c` installs the correct partition function. Descriptor reads, inode I/O, directory iteration, and allocation paths depend on these translations.

## Risks
The sentinel `0xFFFFFFFF` is used for invalid block translation and must not be confused with a valid physical location. VAT bounds use `block > s_num_entries`, which makes off-by-one behavior important. Sparing relocation mutates multiple table copies and assumes sorted entries. Metadata fallback can mask primary metadata failures but depends on correct mirror loading and extent types.

## Test/Build Signals
Runtime signals include debug messages for invalid partitions, VAT overflow, recursive VAT mapping, and metadata mirror fallback warnings. Tests should mount and read images with each partition map type, exercise bad-block relocation on sparable media, and verify metadata mirror fallback behavior on intentionally damaged metadata files.

