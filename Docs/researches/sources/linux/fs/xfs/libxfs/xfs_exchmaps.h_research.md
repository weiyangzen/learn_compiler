# Research: sources/linux/fs/xfs/libxfs/xfs_exchmaps.h

## Purpose

`xfs_exchmaps.h` declares the public libxfs interface for exchanging file mappings between two inodes. It defines the request structure used by callers, the deferred intent structure used internally and by log/defer machinery, flag masks, fork-selection helpers, estimation APIs, intent cache lifecycle, and execution entry points.

## Important APIs And Data Structures

- `struct xfs_exchmaps_intent` records deferred exchange state: participating inodes, starting offsets, remaining block count, optional post-operation sizes, and operation flags.
- `struct xfs_exchmaps_req` is the caller-facing request plus estimator output fields such as data blocks affected, realtime blocks affected, reserved blocks, and number of exchanges.
- `__XFS_EXCHMAPS_INO2_SHORTFORM` is an internal post-operation flag requesting conversion of inode2 back to shortform when possible.
- `XFS_EXCHMAPS_INTERNAL_FLAGS` separates private flags from log-visible flags.
- `XFS_EXCHMAPS_PARAMS` defines the caller-accepted estimation/request parameter mask.
- `xfs_exchmaps_whichfork` and `xfs_exchmaps_reqfork` choose attr or data fork based on flags.
- Declared operations include `xfs_exchmaps_estimate`, `xfs_exchmaps_estimate_overhead`, `xfs_exchmaps_init_intent`, `xfs_exchmaps_finish_one`, `xfs_exchmaps_check_forks`, `xfs_exchmaps_ensure_reflink`, `xfs_exchmaps_upgrade_extent_counts`, and `xfs_exchange_mappings`.

## Control Flow

Callers build `xfs_exchmaps_req`, validate forks with `xfs_exchmaps_check_forks`, estimate affected blocks and transaction overhead with `xfs_exchmaps_estimate`, and schedule the operation with `xfs_exchange_mappings`. The scheduler creates an `xfs_exchmaps_intent`, attaches it to deferred work, and prepares inode flags. Deferred execution calls `xfs_exchmaps_finish_one` repeatedly until all mappings and post-operation cleanup complete.

## Dependencies

The header relies on XFS inode, transaction, file offset, block count, and flag definitions from surrounding includes. It also relies on logged flag definitions from exchange-mapping log item headers outside this file, because it separates internal-only flags from log-visible flags.

## Integration Points

This header is consumed by exchange-mapping implementation code, deferred operation code, log item recovery, and higher-level callers that implement exchange-range behavior. It also advertises the kmem cache lifecycle for intent allocation and destruction.

## Risks

The flag boundary is critical: internal flags must never collide with logged flags, and callers must not pass internal flags. Request output fields must be zero-initialized by callers before estimation, as documented in the struct comment. Fork selection is flag-based, so an incorrect attr-fork flag changes the entire mapping domain and disables data-size exchange assumptions.

## Test And Build Signals

Build signals include consistency between header declarations and `xfs_exchmaps.c`, plus successful checks that internal and logged flags do not overlap. Runtime signals should cover data-fork and attr-fork requests, zero-block no-op requests, estimation output initialization, deferred replay, reflink flag preparation, large extent count upgrades, and rejection of local-format forks.
