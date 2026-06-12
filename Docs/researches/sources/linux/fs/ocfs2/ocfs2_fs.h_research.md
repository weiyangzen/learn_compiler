# Research: sources/linux/fs/ocfs2/ocfs2_fs.h

## Purpose
`ocfs2_fs.h` defines the OCFS2 on-disk format and disk ABI constants. It covers revision levels, superblock location, block/cluster limits, metadata signatures, compatible/incompatible/readonly-compatible feature bits, inode and extent flags, system inode names, directory formats, allocation group formats, indexed directories, refcount blocks, extended attributes, quota file formats, and sizing helpers used by kernel and non-kernel consumers.

## Important APIs/Data Structures
- Disk feature macros include `OCFS2_FEATURE_COMPAT_SUPP`, `OCFS2_FEATURE_INCOMPAT_SUPP`, and `OCFS2_FEATURE_RO_COMPAT_SUPP`, plus individual feature flags for local mount, sparse allocation, inline data, userspace stacks, xattrs, indexed directories, metadata ECC, refcount trees, discontiguous block groups, cluster info, append-DIO, backup superblocks, JBD2 superblocks, unwritten extents, and quotas.
- `struct ocfs2_dinode` is the central on-disk inode and superblock carrier. Its unions store device data, bitmap/journal metadata, superblock data, local allocation bitmaps, chain lists, extents, truncate logs, inline data, or symlink payloads.
- `struct ocfs2_super_block` stores version, state, features, root/system directory block numbers, block/cluster sizing, slot count, UUID/label, cluster stack info, xattr sizing, and directory hash seeds.
- Extent/allocation structures include `ocfs2_extent_rec`, `ocfs2_extent_list`, `ocfs2_extent_block`, `ocfs2_chain_list`, `ocfs2_group_desc`, `ocfs2_truncate_log`, and `ocfs2_local_alloc`.
- Directory structures include `ocfs2_dir_entry`, `ocfs2_dir_block_trailer`, `ocfs2_dx_root_block`, `ocfs2_dx_leaf`, and `ocfs2_dx_entry_list`.
- Refcount and xattr structures include `ocfs2_refcount_block`, `ocfs2_refcount_list`, `ocfs2_xattr_block`, `ocfs2_xattr_header`, `ocfs2_xattr_entry`, `ocfs2_xattr_value_root`, and `ocfs2_xattr_tree_root`.
- Quota disk structures include global/local quota headers, info blocks, dquot records, chunks, and `ocfs2_disk_dqtrailer`.
- Inline sizing helpers compute record capacities for inodes, extent blocks, group descriptors, indexed-directory roots/leaves, local allocations, truncate logs, xattr blocks, refcount blocks, backup superblock locations, and fast symlink capacity.

## Control Flow
The header is declarative, with inline helper logic for capacity and name calculations. Kernel builds receive helpers that accept `struct super_block *` and inspect mounted blocksize plus little-endian disk fields. Non-kernel builds receive blocksize-based variants for userspace tools. `ocfs2_sprintf_system_inode_name()` formats global system inode names directly and slot-local system inode names with a slot number. `ocfs2_gd_is_discontig()` infers a discontiguous block group by checking whether the bitmap size reaches `bg_list` and whether `l_next_free_rec` is nonzero.

## Dependencies
The file includes `linux/magic.h` and relies on Linux fixed-width endian types, mode constants, file attribute flags, `offsetof`, and superblock/inode declarations depending on build context. It is consumed both by kernel OCFS2 code and OCFS2 userspace tooling.

## Integration Points
- Mounted runtime state in `ocfs2.h` mirrors and interprets many fields from `ocfs2_super_block`.
- `namei.c` and inode/dir/alloc/xattr/quota code manipulate `ocfs2_dinode`, directory entries, extent lists, link-count fields, orphan flags, and xattr/quota formats defined here.
- Formatting and fsck/tunefs-style tools depend on these structures as stable disk ABI.
- Tracepoints and validation code use signature strings and validity macros from this disk format.

## Risks
- This is persistent disk ABI. Reordering fields, changing constants, or changing packed/flexible-array structure layout can break existing filesystems and tools.
- Feature-bit support sets must be conservative; adding an unsupported incompatible feature to `OCFS2_FEATURE_INCOMPAT_SUPP` could cause unsafe mounts.
- Sizing helpers are sensitive to offsets and blocksize assumptions. The non-kernel `ocfs2_group_bitmap_size()` body references `sb->s_blocksize` despite taking `blocksize`, which is a build risk for userspace consumers if compiled in that branch.
- Quota, xattr, refcount, and indexed-directory formats all embed counted flexible arrays; validation must enforce counts before use.

## Test/Build Signals
- Build signals include successful kernel compilation and userspace-tool compilation with the intended `__KERNEL__` branch.
- Disk-format test signals include mkfs/fsck/tunefs compatibility, mounting volumes with supported feature combinations, reading/writing all system inode types, validating metadata signatures and checksums, directory indexing, refcount/reflink operation, xattr storage, quota accounting, and backup superblock discovery.
