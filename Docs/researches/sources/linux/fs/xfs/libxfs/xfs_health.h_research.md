# Research: sources/linux/fs/xfs/libxfs/xfs_health.h

## Purpose

`xfs_health.h` defines XFS in-core health tracking masks and the public function declarations used to mark, clear, measure, and export filesystem, group, realtime group, and inode health. It provides a common vocabulary for online scrub, online repair, normal runtime corruption detection, geometry reporting, bulkstat, and health monitoring.

## Important APIs/Data Structures

- Filesystem masks: `XFS_SICK_FS_*` cover summary counters, quotas, quota checks, nlink checks, metadata directory, and metadata path health.
- Realtime group masks: `XFS_SICK_RG_*` cover rt superblock, bitmap, summary, rmapbt, and refcountbt.
- Allocation group masks: `XFS_SICK_AG_*` cover SB, AGF, AGFL, AGI, bnobt, cntbt, inobt, finobt, rmapbt, refcountbt, and indirect bad-inode evidence.
- Inode masks: `XFS_SICK_INO_*` cover inode core, data/attr/CoW forks, directory, xattr, symlink, parent pointers, zapped fork state, forget state, and directory tree state.
- Grouped masks classify primary, secondary, indirect, zapped, and all health evidence for each domain.
- Mark/measure APIs include `xfs_fs_mark_*`, `xfs_group_mark_*`, `xfs_inode_mark_*`, and helpers such as `xfs_btree_mark_sick`, `xfs_dirattr_mark_sick`, and `xfs_da_mark_sick`.
- Inline helpers query health: `xfs_fs_has_sickness`, `xfs_group_has_sickness`, AG/rtgroup wrappers, and `xfs_*_is_healthy`.
- Export functions translate internal state to userspace geometry and bulkstat structures.

## Control Flow

Runtime code marks sick metadata when it sees corruption without necessarily setting the checked bit. Scrub or repair paths mark corruption, mark healthy, or measure both sick and checked masks. Query helpers call the measure functions, inspect the returned sick mask, and return booleans. Export functions translate internal masks into ABI fields in geometry and bulkstat structures.

## Dependencies

The header forward-declares mount, perag, inode, group, btree cursor, directory-attr argument, geometry, bulkstat, and realtime group structures. It depends on health storage in `struct xfs_group` and corresponding mount/inode health fields implemented elsewhere. It also depends on XFS error numbers because `xfs_metadata_is_sick` treats `-EFSCORRUPTED` and `-EFSBADCRC` as health signals.

## Integration Points

- `xfs_ialloc.c` marks AGI or inobt sickness after AGI read/verifier failures and after detecting allocated in-use inodes.
- `xfs_ialloc_btree.c` assigns `XFS_SICK_AG_INOBT` and `XFS_SICK_AG_FINOBT` to btree ops so generic btree code can mark the right metadata sick.
- `xfs_group.h` provides the group object that holds `xg_sick` and `xg_checked`.
- `xfs_fs.h` exposes translated health masks through geometry, bulkstat, scrub, and health monitor ABIs.

## Risks

- Internal health masks must remain synchronized with userspace ABI masks. A new internal flag without export mapping can hide corruption from tools.
- Primary, secondary, and indirect classifications affect how repair and health summaries interpret problems; misclassification can cause stale or misleading health reports.
- `xfs_metadata_is_sick` only maps CRC/corruption errors, so callers must explicitly mark other persistent failure modes.
- Inline `*_is_healthy` helpers check any sickness bit, not only primary evidence.

## Test/Build Signals

- Build signals include consumers of all forward declarations and mask constants.
- Runtime signals include scrub setting and clearing checked/sick bits, AG geometry health fields, bulkstat inode health bits, health monitor events, and unmount notices for unresolved sickness.
- Tests should cover corruption detection, successful repair clearing, zapped inode metadata, indirect AG bad-inode reporting, and geometry/bulkstat translation consistency.
