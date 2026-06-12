# Research: sources/linux/fs/xfs/libxfs/xfs_group.c

## Purpose

`xfs_group.c` implements generic XFS group lifetime management for allocation groups and realtime groups. It stores groups in per-mount xarrays, provides passive and active reference APIs, supports marked iteration, handles insertion/removal, and converts filesystem blocks to groups for lookup.

## Important APIs/Data Structures

- `xfs_group_get`, `xfs_group_hold`, and `xfs_group_put` manage passive references. Passive holders do not keep a group online; the freeing path is responsible for cleaning up objects that still hold passive references.
- `xfs_group_grab`, `xfs_group_next_range`, `xfs_group_grab_next_mark`, and `xfs_group_rele` manage active references. Active refs are for short-term access and fail if the group is being offlined because `xg_active_ref` reached zero.
- `xfs_group_insert` initializes a new `struct xfs_group`, optional busy extent tracking, state locks, hooks, defer drains, and xarray registration.
- `xfs_group_free` erases a group from the xarray, drains deferred intents, frees optional busy extent state, runs an optional type-specific uninit callback, drops the mount's active reference, and schedules RCU freeing.
- `xfs_group_get_by_fsb` maps an FSB to a group number with `xfs_fsb_to_gno` and obtains a passive ref.

## Control Flow

Lookups run under `rcu_read_lock` and load from `mp->m_groups[type].xa`. Passive lookup increments `xg_ref` if a group exists. Active lookup uses `atomic_inc_not_zero(&xg_active_ref)` so groups being removed are skipped. Iteration helpers release the previous active reference before grabbing the next group or next marked xarray entry. Insert sets the mount-owned active ref to one before publishing the group. Free removes the xarray entry first, then performs cleanup and verifies active/passive reference state before RCU freeing.

## Dependencies

The file depends on `xfs_mount` group arrays, Linux xarray APIs, RCU, atomics, XFS tracepoints, defer drain helpers, optional kernel-only extent busy tracking, and group arithmetic from `xfs_group.h`. It includes XFS error and extent busy headers for corruption checks and cleanup.

## Integration Points

- `xfs_ialloc_btree.c` stores `pag_group(pag)` in inode btree cursors via `xfs_group_hold`, so btree cursors carry a group reference while traversing AG metadata.
- `xfs_health.h` exposes group-level health marking around `struct xfs_group`.
- Per-AG and realtime group code use the same generic xarray/lifetime behavior while supplying type-specific uninit logic.
- Mark helpers in `xfs_group.h` and `xfs_group_grab_next_mark` support background scans over groups with pending state.

## Risks

- Reference type confusion is dangerous: passive refs do not prevent offlining, while active refs do. Callers must pair `get/hold` with `put` and `grab/next` with `rele`.
- `xfs_group_next_range` currently increments by one and calls `xfs_group_grab`; if sparse xarray indexes are expected for a type, callers must understand it will not skip holes except through failed grabs.
- Freeing asserts no passive refs and no remaining active refs after dropping the mount ref; leaks or double releases become corruption warnings.
- Optional busy extent state is kernel-only and type-dependent, so insertion failure paths must clean it consistently.

## Test/Build Signals

- Build signals cover xarray, RCU, and kernel/userspace conditional compilation.
- Runtime signals include tracepoints for get/hold/put/grab/rele, corruption checks during `xfs_group_free`, and failures during grow/shrink/offline paths.
- Tests should cover group insertion/removal, active lookup failure during offline, marked iteration, and cursor lifetime paths that hold group references.
