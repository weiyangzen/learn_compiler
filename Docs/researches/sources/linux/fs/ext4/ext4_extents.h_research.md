# Research: sources/linux/fs/ext4/ext4_extents.h

## Purpose
`ext4_extents.h` defines the private on-disk and in-memory extent-tree format used by ext4 extent-based files. It also provides inline helpers for walking extent headers, encoding initialized versus unwritten extent lengths, and packing or unpacking 48-bit physical block addresses.

## Important APIs and Data Structures
`struct ext4_extent_header` prefixes every inode-root, index, and leaf extent node with magic, entry count, capacity, depth, and generation. `struct ext4_extent` is the leaf record mapping a logical block range to a physical block start and an encoded length. `struct ext4_extent_idx` is an internal-node pointer to a lower extent block. `struct ext4_extent_tail` stores the metadata checksum at the end of non-inode extent blocks.

`struct ext4_ext_path` records a traversal path through the tree, including the header, index, extent, buffer head, physical block, and depth information for each level. `struct partial_cluster` tracks whether a bigalloc cluster at an extent-removal boundary can be freed. The main helpers are `EXT_FIRST_EXTENT()`, `EXT_FIRST_INDEX()`, `EXT_LAST_EXTENT()`, `EXT_LAST_INDEX()`, `EXT_MAX_EXTENT()`, `EXT_MAX_INDEX()`, `ext_inode_hdr()`, `ext_block_hdr()`, `ext_depth()`, `ext4_ext_mark_unwritten()`, `ext4_ext_is_unwritten()`, `ext4_ext_get_actual_len()`, `ext4_ext_mark_initialized()`, `ext4_ext_pblock()`, `ext4_idx_pblock()`, `ext4_ext_store_pblock()`, and `ext4_idx_store_pblock()`.

## Control Flow
Extent lookup and mutation code starts at `ext_inode_hdr(inode)` and uses `eh_depth` to decide whether the inode contains leaf extents directly or index entries that point to lower blocks. Traversal fills an `ext4_ext_path` array, where each level records the current header and selected index or extent. Leaf mutation code uses the array-position macros to find free slots, first/last entries, and node capacity.

Unwritten conversion flows rely on `ee_len` encoding. Values up to `EXT_INIT_MAX_LEN` represent initialized extents, except that `0x8000` is a valid initialized length. Values greater than `EXT_INIT_MAX_LEN` represent unwritten extents, with actual length computed by subtracting `EXT_INIT_MAX_LEN`. Physical block fields are split between low 32-bit and high 16-bit fields for both leaf and index records and reconstructed by the pblock helpers.

## Dependencies
The header includes `ext4.h`, so it depends on ext4 block typedefs, inode-private accessors, buffer heads, endian helpers, and `handle_t`. The declared functions are implemented by `extents.c` and related test-only exports. Checksum tails depend on the metadata checksum conventions defined in the broader ext4 code.

## Integration Points
`extents.c` consumes this header for extent tree lookup, insertion, split, truncate, conversion, fiemap, and replay operations. `inode.c` reaches extent mapping through declarations in `ext4.h`, while extent-specific implementation code relies on these structures for the actual tree format. `extents-test.c` uses this header directly to construct a depth-0 test tree and validate split/convert behavior. When `CONFIG_EXT4_KUNIT_TESTS` is enabled, `ext4_ext_space_root_idx_test()` and `ext4_split_convert_extents_test()` expose targeted hooks for the KUnit test module.

## Risks
The structures are on-disk ABI, so field size, order, endian handling, and magic values are compatibility-sensitive. Extent length encoding is subtle because the high bit of `ee_len` distinguishes unwritten extents except for the `0x8000` initialized special case. Path macros assume valid `eh_entries` and `eh_max`; corrupt headers can produce invalid pointers unless callers validate first. Physical block packing shifts high bits through a two-step shift; mistakes here would corrupt mappings above 32 bits. Bigalloc partial-cluster state must remain consistent with extent removal or blocks can be leaked or freed while still referenced.

## Test and Build Signals
Build coverage comes from ext4 extent-enabled builds and KUnit builds with `CONFIG_EXT4_KUNIT_TESTS`. Test signals include KUnit coverage in `extents-test.c` for split/convert behavior, xfstests covering fallocate, unwritten extent conversion, truncate, punch hole, fiemap, bigalloc, and journal replay, plus metadata checksum validation for extent blocks.
