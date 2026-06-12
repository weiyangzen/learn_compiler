# Research: sources/linux/fs/xfs/scrub/health.c

## Purpose
`health.c` bridges scrub results to XFS in-core health state. It maps scrub types to sickness flags, marks objects healthy or corrupt, suppresses unreliable cross-references, and records whether primary health problems remain.

## Important APIs/Data Structures
`enum xchk_health_group` classifies health scope as filesystem, AG, inode, realtime group, or none. `type_to_health_flag` maps scrub type to group and mask. Public functions include `xchk_health_mask_for_scrub_type`, `xchk_mark_healthy_if_clean`, `xchk_file_looks_zapped`, `xchk_update_health`, `xchk_ag_btree_del_cursor_if_sick`, and `xchk_health_record`.

## Control Flow
Scrub setup chooses a default sick mask from the scrub type. After a scrub or repair pass, `xchk_update_health` checks corruption flags; bad results mark the mapped object corrupt, while clean results clear the sick and healthy masks. The special HEALTHY scrub clears indirect marks after a clean global scan. Cross-reference cursors are dropped if their btree is already known sick.

## Dependencies
This file depends on `xfs_health` object health APIs, per-AG/per-rtgroup iterators, btree cursor sickness masks, scrub flags, and inode sickness helpers.

## Integration Points
Every scrubber uses this indirectly through the scrub framework. Repairers that rebuild multiple structures can expand `sc->sick_mask` or `sc->healthy_mask` before health update.

## Risks
Incorrect scrub-type mapping can set or clear the wrong health bit. Dropping sick xref cursors avoids false conclusions but can reduce diagnostic depth. Inode repair adds `XFS_SICK_INO_FORGET` so inactivation does not propagate stale sickness.

## Test/Build Signals
Tests should verify scrub type to mask mappings, healthy/corrupt transitions for FS/AG/inode/rtgroup scopes, HEALTHY scrub indirect clearing, and `XFS_SCRUB_OFLAG_XFAIL` when xref cursors are discarded.
