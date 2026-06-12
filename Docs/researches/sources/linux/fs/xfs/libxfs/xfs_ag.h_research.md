# Research: sources/linux/fs/xfs/libxfs/xfs_ag.h

## Purpose
`xfs_ag.h` declares the per-allocation-group interfaces and data structures shared by XFS allocation, inode allocation, growfs, scrub, repair, and geometry code. It defines the in-core `xfs_perag` state, per-AG reservation records, AG operational flags, reference helpers, iteration macros, geometry validators, and grow/shrink prototypes.

## Important APIs/data structures
- `struct xfs_ag_resv` tracks original reserved blocks, currently reserved blocks, and original requested reservation size.
- `struct xfs_perag` embeds `struct xfs_group` and caches AGF/AGI information: btree levels, freelist count, free blocks, longest free extent, btree blocks, inode counts, inode search hints, refcount level, reservation pools, and inode-number bounds.
- Operational flags include `XFS_AGSTATE_AGF_INIT`, `XFS_AGSTATE_AGI_INIT`, `XFS_AGSTATE_PREFERS_METADATA`, `XFS_AGSTATE_ALLOWS_INODES`, and `XFS_AGSTATE_AGFL_NEEDS_RESET`, with generated accessors.
- Reference helpers wrap generic group APIs: `xfs_perag_get/put/hold` for passive references and `xfs_perag_grab/rele` for active references.
- Iteration helpers include `xfs_perag_next*` and `for_each_perag_wrap*`.
- Geometry helpers include `xfs_verify_agbno`, `xfs_verify_agbext`, `xfs_verify_agino`, `xfs_ag_contains_log`, `xfs_agbno_to_fsb`, `xfs_agbno_to_daddr`, and `xfs_agino_to_ino`.

## Control flow
The header itself has no runtime loop beyond inline helpers, but it defines the control patterns used by callers. AG iteration grabs an active perag, advances with `xfs_perag_next_wrap`, releases the previous perag, and optionally wraps to a restart AG until a stop AG is reached. Validation helpers compare AG-relative block and inode numbers against precomputed group bounds. Conversion helpers translate AG-relative addresses to filesystem block, disk address, or inode numbers using the perag's mount and AG number.

## Dependencies
The header includes `xfs_group.h` and forward-declares mount, transaction, and perag types. Kernel-only fields depend on atomic, spinlock, radix-tree, delayed-work, and online-repair config support through surrounding kernel headers. Its prototypes tie into allocation, inode allocation, growfs, scrub, and geometry APIs implemented elsewhere.

## Integration points
Nearly every allocation-group-aware XFS subsystem includes this header to acquire perag references, read cached AG state, test AG status, or validate AG-relative addresses. Allocation uses `pagf_*` fields, reservation code uses `pag_meta_resv` and `pag_rmapbt_resv`, inode code uses `pagi_*` and inode-range values, and scrub/repair uses health and alternate btree-height fields.

## Risks
The main risk is stale or inconsistent cached state in `struct xfs_perag`, since allocation decisions and verifiers trust these fields after AGF/AGI initialization. Reference helper misuse can leak perag references or release active references too early. AG wrap iteration is lock-order-sensitive because allocation code avoids wrapping below already locked AGs in a transaction.

## Test/build signals
Build coverage should include kernel and libxfs contexts, online repair enabled and disabled, and inode/allocation users. Runtime signals include correct AG iteration over wrap boundaries, validation failures on out-of-range AG block/inode numbers, perag reference leak detection, and grow/shrink tests that update `xg_block_count`, `agino_min`, and `agino_max`.
