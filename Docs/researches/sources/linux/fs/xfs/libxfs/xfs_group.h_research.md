# Research: sources/linux/fs/xfs/libxfs/xfs_group.h

## Purpose

`xfs_group.h` declares the generic group object used to represent XFS allocation groups and realtime groups, plus inline geometry and address conversion helpers. It defines the common lifetime, health, busy extent, defer-drain, and rmap hook state shared by group-like metadata containers.

## Important APIs/Data Structures

- `struct xfs_group` contains the mount pointer, group number, group type, passive and active reference counters, precalculated usable block limits, and kernel-only state.
- Kernel-only fields include busy extent tracking or zoned reset linkage, checked/sick health bitsets protected by `xg_state_lock`, deferred intent drain state, and rmap update hooks.
- Reference and lookup declarations mirror `xfs_group.c`: passive `get/hold/put`, active `grab/next/rele`, insertion, free, and FSB lookup.
- Mark macros wrap xarray marks for a group's mount/type/index.
- Geometry helpers include `xfs_group_max_blocks`, `xfs_groups_to_rfsbs`, `xfs_group_start_fsb`, `xfs_gbno_to_fsb`, `xfs_gbno_to_daddr`, `xfs_fsb_to_gno`, `xfs_fsb_to_gbno`, `xfs_verify_gbno`, and `xfs_verify_gbext`.

## Control Flow

The header is primarily declarative. Callers obtain or already hold a group, use inline helpers to convert between group-relative block numbers and filesystem or disk addresses, and verify group-relative blocks or extents before issuing metadata I/O or allocation operations. Mark macros update group xarray metadata for scan queues.

## Dependencies

The declarations depend on `struct xfs_mount`, `enum xfs_group_type`, XFS block typedefs, xarray mark types, atomics, spinlocks, and kernel-only XFS support structures. Address helpers require `mp->m_groups[type]` fields such as `blocks`, `blklog`, `blkmask`, `start_fsb`, and `has_daddr_gaps`.

## Integration Points

- `xfs_group.c` implements the declared lifetime and xarray functions.
- `xfs_ialloc_btree.c` uses `xfs_group_hold` through per-AG wrappers to attach groups to btree cursors.
- `xfs_health.h` uses `struct xfs_group` to store group sickness and checked flags.
- Allocation and realtime code can share block validation and DADDR conversion without embedding AG-specific assumptions.

## Risks

- Address conversion differs when `has_daddr_gaps` is true; callers that bypass `xfs_gbno_to_daddr` can produce wrong disk addresses for gapped layouts.
- `xfs_fsb_to_gno` returns zero when `blklog` is zero, which is valid only for single-group or uninitialized geometry cases.
- Verification helpers rely on accurate `xg_block_count` and `xg_min_gbno`; stale geometry can accept or reject the wrong blocks.
- The health fields are kernel-only and require `xg_state_lock`; direct access without locking risks races.

## Test/Build Signals

- Build signals include both kernel and libxfs userspace configurations because many fields are under `__KERNEL__`.
- Runtime signals include group block verification failures, wrong DADDR calculations, and group health reporting mismatches.
- Tests should include AG and realtime group conversions, gapped realtime layouts, boundary checks at `xg_min_gbno` and `xg_block_count`, and group mark scans.
