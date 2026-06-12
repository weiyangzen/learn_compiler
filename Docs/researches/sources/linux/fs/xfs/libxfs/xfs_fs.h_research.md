# Research: sources/linux/fs/xfs/libxfs/xfs_fs.h

## Purpose

`xfs_fs.h` defines the XFS userspace ABI: ioctl numbers, request/response structures, geometry limits, health-report bit assignments, scrub commands, bulkstat/inumbers formats, handle interfaces, exchange-range interfaces, health monitor events, and basic block conversion macros. It must remain C++-compilable and stable for userspace programs.

## Important APIs/Data Structures

- Mapping and extent queries: `struct getbmap`, `struct getbmapx`, `BMV_IF_*`, `BMV_OF_*`, and `XFS_FMR_OWN_*` describe file block maps and fsmap owners.
- Filesystem geometry: `struct xfs_fsop_geom_v1`, `_v4`, and current `struct xfs_fsop_geom` report superblock-derived geometry, feature flags, realtime group details, and filesystem health fields.
- AG/realtime group geometry: `struct xfs_ag_geometry` and `struct xfs_rtgroup_geometry` expose per-group length, free/inode counts, health bits, and zoned write pointer metadata.
- Bulk inode interfaces: legacy `struct xfs_bstat` and newer `struct xfs_bulkstat`, `struct xfs_inogrp`, `struct xfs_inumbers`, `struct xfs_bulk_ireq`, and flexible request containers carry inode inventory and health data.
- Handle and attribute ioctls: `xfs_fsop_handlereq_t`, `xfs_attrlist_cursor_t`, `struct xfs_attrlist`, `struct xfs_attrlist_ent`, `xfs_attr_multiop_t`, `xfs_handle_t`, and `xfs_fid_t` define the file-handle and by-handle attr ABI.
- Scrub ABI: `struct xfs_scrub_metadata`, `struct xfs_scrub_vec`, `struct xfs_scrub_vec_head`, `XFS_SCRUB_TYPE_*`, and `XFS_SCRUB_*FLAG_*` define online check/repair command inputs and outputs.
- Parent pointer and atomic exchange ABI: `struct xfs_getparents*`, `struct xfs_exchange_range`, and `struct xfs_commit_range` expose newer parent iteration and restartable data exchange operations.
- Health monitor ABI: event domain/type constants and `struct xfs_health_monitor_event` describe filesystem, group, inode, media, shutdown, and file-range events.
- Ioctl numbers: `XFS_IOC_*` macros bind the structures to stable ioctl command numbers.

## Control Flow

The file has little code flow beyond inline helpers for project IDs and parent-record iteration. Userspace fills a request structure, invokes an `XFS_IOC_*` ioctl, and receives updated fields or flexible-array records. Kernel code validates flags against `*_ALL` masks, copies structures across the user boundary, performs the operation, and returns counts, cursors, error flags, or health masks.

## Dependencies

The ABI depends on Linux fixed-width integer types, `__user` annotations, VFS ioctl macros such as `_IOR/_IOW/_IOWR`, generic fs flags, and generic fsmap owner macros. It also assumes XFS scalar typedefs for inode numbers, offsets, project IDs, and block units are available from surrounding XFS headers.

## Integration Points

- `xfs_health.h` internal sickness bits are translated into `XFS_FSOP_GEOM_SICK_*`, `XFS_AG_GEOM_SICK_*`, `XFS_RTGROUP_GEOM_SICK_*`, and `XFS_BS_SICK_*` masks exposed here.
- `xfs_ialloc.c` indirectly supports the bulkstat and inumbers ioctls by maintaining accurate inobt/finobt records and AGI inode counts.
- Scrub and repair code use `XFS_SCRUB_TYPE_INOBT`, `XFS_SCRUB_TYPE_FINOBT`, and AG geometry health fields to report inode allocation btree state.
- Filesystem growth, reservation, eofblock trimming, media verification, and handle operations use this file as the boundary contract between tools and the kernel.

## Risks

- This is userspace ABI; structure size, field order, ioctl numbers, and flag meanings cannot be changed casually.
- Flexible-array request sizing macros must match kernel copy-in/copy-out expectations or user buffers can be overrun or underfilled.
- Health bit mappings must stay synchronized with internal health masks or userspace will misreport corruption.
- Many reserved fields must be zero on input and zeroed on output; failing this can leak kernel data or break future extension.
- The file intentionally supports legacy interfaces, so changes must preserve old xfsprogs and application behavior.

## Test/Build Signals

- Compile signals include kernel and xfsprogs builds, plus C++ include checks because the header states it must compile with C++ compilers.
- ABI validation should include ioctl structure size checks across 32-bit and 64-bit userspace where relevant.
- Functional signals include xfs_info geometry output, bulkstat/inumbers behavior, scrub/scrubv command results, parent pointer iteration, exchange range dry-runs, health monitor setup, and media verification ioctl handling.
