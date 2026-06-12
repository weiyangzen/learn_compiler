# Research: sources/linux/fs/xfs/libxfs/xfs_format.h

## Purpose

`xfs_format.h` is the central XFS on-disk format contract for general filesystem metadata. It defines the persistent layout and magic values for superblocks, allocation group headers, realtime metadata, inodes, inode allocation btree records, rmap/refcount/bmap btrees, dquots, remote symlinks, ACLs, and common conversion helpers. It is a format header, not an algorithm module; most code in this subset consumes these definitions to interpret or update metadata buffers.

## Important APIs/Data Structures

- Superblock formats: `struct xfs_sb` is the in-core representation; `struct xfs_dsb` is the big-endian on-disk representation. Feature fields include legacy `sb_versionnum` and v5 feature masks for compat, ro-compat, incompat, and log-incompat features.
- Allocation group headers: `struct xfs_agf`, `struct xfs_agi`, and `struct xfs_agfl` define free-space state, inode allocation state, and AG freelist state. `XFS_AGI_*` logging bits are consumed by inode allocation code to log only changed AGI regions.
- Inode format: `struct xfs_dinode`, `enum xfs_dinode_fmt`, `XFS_DIFLAG_*`, `XFS_DIFLAG2_*`, fork size/address macros, and timestamp conversion helpers define how inode cores and forks are represented on disk.
- Inode allocation btree record formats: `xfs_inobt_rec_t`, `xfs_inobt_rec_incore_t`, `xfs_inobt_key_t`, and `xfs_inobt_ptr_t` define the inobt/finobt record shape, including sparse inode chunks via `ir_holemask`, `ir_count`, `ir_freecount`, and `ir_free`.
- Address conversion macros: `XFS_AGB_TO_FSB`, `XFS_FSB_TO_AGNO`, `XFS_FSB_TO_AGBNO`, `XFS_AGB_TO_DADDR`, `XFS_INO_TO_*`, and `XFS_AGINO_TO_*` are the arithmetic backbone for mapping between inode numbers, AG-local inode numbers, filesystem blocks, AG blocks, and disk addresses.
- Btree block formats: `struct xfs_btree_block`, short/long header structures, header length macros, and CRC offsets define generic btree block storage used by inobt and other btrees.
- Realtime and metadata definitions: realtime superblock/word formats, metadir file type enum, rmap/refcount records, dquot formats, symlink headers, and ACL layouts are also defined here.

## Control Flow

This header has no runtime control flow beyond inline helpers. Consumers first validate feature bits and structure magic, then use conversion macros to locate metadata. For inode allocation, callers read an AGI buffer, use `agi_root`/`agi_free_root` and btree record definitions to traverse inobt/finobt, and log AGI changes by selecting `XFS_AGI_*` bits from this file. For inode lookup, code decomposes an inode number through `XFS_INO_TO_AGNO`, `XFS_INO_TO_AGINO`, `XFS_INO_TO_AGBNO`, and `XFS_INO_TO_OFFSET`.

## Dependencies

The file assumes core XFS scalar typedefs and endian types are already available from surrounding headers. It forward-declares mount, transaction, inode, buffer, and fork types. Many macros depend on `struct xfs_mount` geometry fields such as `m_sb`, `m_blkbb_log`, `m_agno_log`, and `m_ino_geo`.

## Integration Points

- `xfs_ialloc.c` uses `struct xfs_agi`, `xfs_inobt_rec_incore_t`, inode number macros, `XFS_AGI_*` logging flags, and `struct xfs_dinode` initialization rules.
- `xfs_ialloc_btree.c` consumes inobt/finobt magic numbers, btree block header sizes, inobt record/key/pointer types, and AGI root/level/block-count fields.
- `xfs_group.h` complements the older AG conversion macros by adding generic group-to-FSB/DADDR helpers for AG and realtime group abstractions.
- `xfs_health.h` maps internal health categories onto AG, inode, filesystem, and realtime metadata objects that are structurally defined here.

## Risks

- This is persistent ABI. Field reordering, type width changes, endian changes, or logging bit drift can corrupt existing filesystems or break repair/replay tooling.
- The in-core and on-disk superblock structures must remain semantically synchronized, including compatibility with older `features2` placement.
- Sparse inode record semantics are subtle: `ir_free` marks free allocated inodes, while `ir_holemask` marks physically absent inode ranges.
- Many macros depend on valid mount geometry; corrupt or unverified superblock values can turn simple arithmetic into invalid block or inode addresses.
- CRC offsets and magic values are used by buffer verifiers, so edits must be mirrored in verifier expectations and userspace tooling.

## Test/Build Signals

- Build failures usually surface as widespread XFS compile errors because this header is included by most libxfs and kernel XFS modules.
- Runtime validation signals include AGI/AGF/superblock verifier failures, CRC errors, btree corruption reports, and xfs_repair incompatibility.
- Focused tests should cover mkfs/mount, growfs, inode allocation/free, sparse inode filesystems, finobt/inobt-count feature combinations, bigtime/nrext64 inode formatting, and scrub/repair paths.
