# Research: sources/linux/include/uapi/linux/btrfs_tree.h

## Purpose
This UAPI header describes Btrfs on-disk and search-tree item formats that user space can retrieve through tree-search ioctls. It defines tree object IDs, item key types, packed little-endian structures, superblock layout, extent/reference records, device/chunk records, inode/root metadata, balance state, quotas, verity, and remap items.

## Important APIs/data structures
Important constants include `BTRFS_MAGIC`, tree object IDs such as root, extent, chunk, dev, fs, checksum, quota, free-space, block-group, RAID-stripe, and remap trees, plus key types such as inode, dir, extent data, root item/ref, block group, device, chunk, qgroup, UUID, and remap keys. Core structures include `btrfs_disk_key`, `btrfs_key`, `btrfs_header`, `btrfs_root_backup`, `btrfs_item`, `btrfs_leaf`, `btrfs_node`, `btrfs_dev_item`, `btrfs_stripe`, `btrfs_chunk`, `btrfs_super_block`, extent/reference structs, inode/root/dir structs, disk balance args, file extent items, device replace stats, block group items, qgroup status/info/limit items, verity descriptor items, and remap items. Inline helpers include `btrfs_dir_flags_to_ftype`, `btrfs_legacy_root_item_size`, `chunk_to_extended`, `extended_to_chunk`, and `btrfs_qgroup_level`.

## Control flow
The header has little runtime logic. Consumers use tree-search ioctl records from `btrfs.h`, inspect each returned key type, cast item payloads to the matching packed structure, and convert little-endian fields to host order. Helper functions normalize file type flags, legacy root item size, block-group profile encoding, and qgroup levels.

## Dependencies
It includes `linux/btrfs.h`, `linux/types.h`, and `stddef.h` or `linux/stddef.h`. It depends on little-endian type aliases (`__le*`) and flexible-array macros provided by Linux UAPI infrastructure.

## Integration points
The header is consumed by filesystem inspection, repair, send/receive support, quota reporting, and tests that decode Btrfs metadata without using private kernel structs. It complements `linux/btrfs.h`, whose search ioctl returns the item payloads described here.

## Risks
All structures are packed on-disk ABI; alignment assumptions, endian conversion, and flexible array sizing are critical. Many key values are reserved, obsolete, or intentionally retained to avoid reuse conflicts, so tools must not repurpose them. The superblock and root item contain compatibility fields whose validity depends on generation and feature flags.

## Test/build signals
Build checks should compile user-space metadata parsers and assert expected structure offsets/sizes. Runtime tests should decode real and synthetic filesystems across feature combinations, verify tree-search payload casting by key type, and compare parsed superblock/root/extent/device/quota values with `btrfs inspect-internal` style output.
