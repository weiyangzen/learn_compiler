# Research: sources/linux/fs/xfs/libxfs/xfs_da_format.h

## Purpose
Defines the on-disk layout for XFS directory, directory/attribute btree, attribute leaf, remote attribute, and parent pointer records. It centralizes magic values, packed structs, typed offsets, variable-length entry accessors, alignment calculations, and CRC-enabled v3 header layouts.

## Important APIs/Data Structures
- DA btree formats: `struct xfs_da_blkinfo`, `struct xfs_da3_blkinfo`, node magic constants, `struct xfs_da_node_hdr`, `struct xfs_da3_node_hdr`, `struct xfs_da_node_entry`, `struct xfs_da_intnode`, and `struct xfs_da3_intnode`.
- Directory formats: dir2/dir3 block/data/free/leaf magic constants, file type constants, `xfs_dir2_data_off_t`, `xfs_dir2_dataptr_t`, `xfs_dir2_off_t`, and `xfs_dir2_db_t`.
- Shortform directory structs and helpers: `struct xfs_dir2_sf_hdr`, `struct xfs_dir2_sf_entry`, `xfs_dir2_sf_hdr_size`, `xfs_dir2_sf_get_offset`, `xfs_dir2_sf_put_offset`, and `xfs_dir2_sf_firstentry`.
- Data/block directory structs: `struct xfs_dir2_data_hdr`, `struct xfs_dir3_data_hdr`, `struct xfs_dir2_data_entry`, `struct xfs_dir2_data_unused`, `xfs_dir2_data_unused_tag_p`, `struct xfs_dir2_block_tail`, and `xfs_dir2_block_leaf_p`.
- Leaf/free directory structs: `struct xfs_dir2_leaf_hdr`, `struct xfs_dir3_leaf_hdr`, `struct xfs_dir2_leaf_entry`, `struct xfs_dir2_leaf_tail`, `xfs_dir2_leaf_bests_p`, `struct xfs_dir2_free`, and `struct xfs_dir3_free`.
- Attribute formats: shortform attr structs, attr leaf header/entry structs, local and remote name/value structs, v3 attr leaf structs, attr namespace bits, and attr entry size helpers.
- Remote attr and parent pointer records: `struct xfs_attr3_rmt_hdr`, `XFS_ATTR3_RMT_CRC_OFF`, `struct xfs_parent_rec`, and `xfs_attr3_rmt_buf_space`.

## Control Flow
This header is declarative, but its inline helpers encode layout navigation. Directory code uses geometry plus helpers to find variable-length shortform entries, block leaf arrays, leaf bests arrays, unused-entry tags, and directory block byte sizes. Attribute code uses helper functions to choose the correct v2/v3 leaf entry base and compute name/value storage sizes with the historical padding rules required by the on-disk format.

## Dependencies
- Requires kernel/XFS fixed-width types, endian annotations, `uuid_t`, `offsetof`, `round_up`, and mount/superblock structures referenced by prototypes and inline helpers.
- The exported verifier prototype `xfs_da3_blkinfo_verify` is implemented by the btree code.
- `xfs_attr3_rmt_buf_space` is implemented by remote attribute code outside this file.

## Integration Points
- Consumed by all dir2/dir3, attr leaf, remote attr, parent pointer, and DA btree implementations.
- Magic constants are used by buffer verifiers to identify metadata block types.
- CRC offsets feed metadata checksum verification and update paths.
- The parent pointer record format integrates directory names with xattr values for parent tracking.
- `xfs_dir2_dirblock_bytes` is used during mount geometry initialization to size directory blocks.

## Risks
- These structs are on-disk ABI; changing field order, sizes, alignment, or helper formulas can make existing filesystems unreadable.
- Variable-length directory and attribute entries rely on accessor helpers; direct `sizeof` assumptions can break packed/flexible-array layouts.
- The attr local/remote entry size helpers intentionally preserve historical padding behavior, including architecture quirks; simplifying them is unsafe.
- v2 and v3 structures often share payload layouts but not headers; code must use magic or mount features to select correct offsets.
- File type and namespace constants represent persisted values and require feature compatibility consideration for new values.

## Test/Build Signals
- Broad compile coverage catches mismatches in struct names, magic constants, and helper prototypes.
- xfs_repair, mkfs, mount, directory, xattr, parent pointer, and metadata CRC tests are the practical validation surface.
- Cross-architecture builds are valuable because packed structs, unaligned accessors, and attr padding formulas are layout-sensitive.
