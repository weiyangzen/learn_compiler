# Research: sources/linux/fs/xfs/libxfs/xfs_quota_defs.h

## Purpose
Defines quota-related scalar types, flags, reservation constants, mount-state predicates, transaction quota modification flags, dquot verifier prototypes, timestamp conversion prototypes, and quota inode metadir helpers shared by kernel and userspace source trees.

## Important APIs and Data Structures
Defines `xfs_qcnt_t`, `xfs_dqtype_t`, `XFS_DQUOT_LOGRES`, `XFS_IS_*QUOTA*` predicates, `XFS_QMOPT_*` flags, `XFS_TRANS_DQ_*` aliases, `XFS_QMOPT_QUOTALL`, and `XFS_QMOPT_RESBLK_MASK`. Declares `xfs_dquot_verify`, `xfs_dqblk_verify`, `xfs_calc_dquots_per_chunk`, `xfs_dqblk_repair`, dquot timestamp converters, quota inode path/metafile type helpers, sick-mask lookup, and quota inode load/create/link helpers.

## Control Flow
The header mostly defines constants and inline mapping helpers. `xfs_dqinode_path` maps user, group, and project quota types to directory component names. `xfs_dqinode_metafile_type` maps those quota types to metadata file types and asserts on unknown types.

## Dependencies
Depends on log-format quota flags, dquot and dqblk disk structures, mount quota flags, metadata file type definitions, XFS assertion macros, and transaction/inode types.

## Integration Points
Quota manager, transaction accounting, log reservation calculation, metadir quota inode code, scrub/health reporting, and userspace libxfs include this shared header. `XFS_DQUOT_LOGRES` feeds transaction reservation sizing for operations that may touch multiple dquots.

## Risks
`XFS_QMOPT_*` values are explicitly non-persistent and must not be stored on disk. The dquot log reservation assumes a worst-case six dquot updates plus log format items; underestimating it risks transaction reservation failures. Type-to-path mappings must stay aligned with metadir quota inode naming.

## Test and Build Signals
Build signals include quota code compiling in kernel and userspace trees. Runtime coverage includes user/group/project quota enablement, enforcement predicates, dquot verification and repair, quota timestamp conversion, and quota inode loading or creation through metadir helpers.
