# Research: sources/linux/fs/xfs/xfs_health.c

## Purpose
This file implements XFS health state tracking for filesystem, allocation-group, realtime-group, inode, bmap, btree, directory, and attr metadata. It records sick/checked masks, reports metadata errors to fsnotify/fserror and healthmon, maps internal masks to ioctl output masks, and warns about uncorrected corruption at unmount.

## Important APIs and Data Structures
- Mark/measure APIs exist for filesystem, group, AG number, realtime group number, and inode health state.
- `struct ioctl_sick_map` maps internal `XFS_SICK_*` bits to public ioctl sickness bits.
- `xfs_fsop_geom_health`, `xfs_ag_geom_health`, `xfs_rtgroup_geom_health`, and `xfs_bulkstat_health` format health state into ioctl/bulkstat structures.
- `xfs_healthmon_fs_mask`, `xfs_healthmon_perag_mask`, `xfs_healthmon_rtgroup_mask`, and `xfs_healthmon_inode_mask` translate masks for health monitor events.
- `xfs_bmap_mark_sick`, `xfs_btree_mark_sick`, `xfs_dirattr_mark_sick`, and `xfs_da_mark_sick` are convenience reporters for subsystem corruption.

## Control Flow
Mark-sick functions assert valid masks, trace the event, update sick bits under the relevant spinlock, report metadata errors, and emit healthmon events. Mark-corrupt functions additionally set checked bits. Mark-healthy functions clear sick bits, set checked bits, and clear secondary bits when primary bits are gone. Measure functions sample sick and checked masks under locks.

Unmount scans all AGs and realtime groups plus fs-level health. If unfixed metadata corruption remains, it warns the administrator to run repair. If filesystem counters are sick alongside other corruption, it marks counters healthy to avoid leaving a dirty log that would block repair. Formatting functions iterate mapping tables and copy checked/sick bits into public geometry or bulkstat fields.

## Dependencies
The file depends on XFS mount, inode, AG, rtgroup, btree, da/bmap identifiers, quota and realtime sick masks, tracepoints, fserror/fsnotify reporting, healthmon, and spinlock-protected state fields.

## Integration Points
Scrub, repair, btree, bmap, dir/attr, parent-pointer, mount, unmount, ioctl geometry, bulkstat, and health monitor code use this file to publish metadata health. `xfs_handle.c` marks parent-pointer corruption through `xfs_inode_mark_sick`.

## Risks
Mask correctness is critical because filesystem, AG, realtime group, and inode masks have different valid bit sets. Clearing secondary corruption bits when primary bits clear encodes policy that must match repair behavior. Unmount counter handling is intentionally nuanced because dirty logs and repair tooling interact badly.

## Test and Build Signals
Tests should cover sick/corrupt/healthy transitions, checked-bit reporting, secondary-bit clearing, geometry and bulkstat mask translation, unmount warning behavior, healthmon event masks, btree-to-health routing, and parent-pointer corruption. The visible source has a duplicated `for_each_sick_map(ag_map, m)` line in `xfs_healthmon_perag_mask`, which is a compile/build signal.
