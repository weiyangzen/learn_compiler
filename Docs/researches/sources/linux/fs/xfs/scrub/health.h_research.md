# Research: sources/linux/fs/xfs/scrub/health.h

## Purpose
`health.h` exposes the scrub health integration API used by setup, scrub, repair, and cross-reference code.

## Important APIs/Data Structures
The header declares `xchk_health_mask_for_scrub_type`, `xchk_update_health`, `xchk_ag_btree_del_cursor_if_sick`, `xchk_mark_healthy_if_clean`, `xchk_file_looks_zapped`, and `xchk_health_record`.

## Control Flow
Callers query the default health mask for a scrub type, optionally add extra healthy bits after clean checks, avoid scanning zapped inode metadata during first-pass scrub, update health after scrub/repair, and perform a global health-record scan for lingering primary problems.

## Dependencies
Consumers must provide `struct xfs_scrub`, `struct xfs_btree_cur`, and XFS sickness mask definitions through surrounding XFS scrub headers.

## Integration Points
This header is included by scrub setup and individual scrubbers that need to coordinate health state with cross-reference availability or repair coverage.

## Risks
The functions operate on scrub context flags and masks; incorrect caller state can hide cross-reference failures or clear health prematurely. `xchk_file_looks_zapped` should be used only with inode zapped masks.

## Test/Build Signals
Compile-time coverage comes from AG, inode, FS, and realtime group scrubbers. Runtime tests should check that clean, corrupt, repaired, and already-fixed paths update the expected health masks.
