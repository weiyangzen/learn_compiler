# Research: sources/linux/fs/btrfs/space-info.h

## Purpose

`space-info.h` declares the Btrfs space accounting contract shared by allocation, reservation, block reserve, statfs, reclaim, and mount/open code. It defines the reservation flush policies, reclaim state machine states, space-info subgroup identifiers, the `btrfs_space_info` structure, counter update helpers, and exported APIs implemented by `space-info.c`.

## Important APIs and Data Structures

- `enum btrfs_reserve_flush_enum` defines reservation behavior from no-flush through limited flush, eviction flush, data flush, all flush, all-flush-with-global-steal, and emergency reservation.
- `enum btrfs_flush_state` defines the ordered reclaim actions used by the reclaim machinery: delayed items, delayed refs, delalloc variants, chunk allocation, delayed iputs, transaction commit, zone reset, and zone reclaim.
- `enum btrfs_space_info_sub_group` names primary, data relocation, and tree-log subgroups. `BTRFS_SPACE_INFO_SUB_GROUP_MAX` fixes the current subgroup array size.
- `struct btrfs_space_info` is the central per-space accounting object. It stores logical and disk totals, used/reserved/pinned/may-use/readonly/zone-unusable counters, chunk sizing, allocation flags, ticket lists, block-group lists by RAID type, sysfs kobjects, reclaim counters, and periodic/dynamic reclaim state.
- `btrfs_mixed_space_info()` identifies mixed data+metadata accounting.
- `DECLARE_SPACE_INFO_UPDATE()` generates locked update helpers for selected counters and records tracepoints plus underflow warnings.
- `btrfs_space_info_used()` computes used logical space, optionally including `bytes_may_use`.
- `btrfs_space_info_free_bytes_may_use()` is an inline release helper that decrements `bytes_may_use` and immediately tries to grant pending tickets.
- `btrfs_space_info_type_str()` maps type flags to human-readable strings for diagnostics.

## Control Flow

Callers initialize the model through `btrfs_init_space_info()` and attach block groups with `btrfs_add_bg_to_space_info()`. Reservation call sites locate a target via `btrfs_find_space_info()` or cached pointers, then call `btrfs_reserve_metadata_bytes()` or `btrfs_reserve_data_bytes()` with one of the flush enum values.

When users of reserved bytes release accounting, they use helpers such as `btrfs_space_info_free_bytes_may_use()` or the update helpers while holding `space_info->lock`. Releasing may wake blocked reservation tickets through `btrfs_try_granting_tickets()`.

Reclaim policy is controlled by the exported periodic reclaim and threshold APIs. Space users report reclaimable-byte deltas with `btrfs_space_info_update_reclaimable()`, mark readiness with `btrfs_set_periodic_reclaim_ready()`, calculate thresholds with `btrfs_calc_reclaim_threshold()`, and run sweeps with `btrfs_reclaim_sweep()`.

## Dependencies

The header includes Btrfs volume definitions, trace events, and kernel primitives for spinlocks, lists, kobjects, lockdep, wait queues, and rw semaphores. It forward declares `btrfs_fs_info` and `btrfs_block_group` but exposes fields that integrate directly with block group lists, sysfs allocation directories, reclaim workers, and reservation ticket queues.

## Integration Points

- Allocation code reads and updates `btrfs_space_info` counters while placing block groups into `block_groups[]`.
- `space-info.c` implements the declared reservation, reclaim, and diagnostic APIs.
- `block-rsv.c` uses the flush enum and counter helpers to reserve and release metadata bytes.
- `super.c` and statfs paths use exported helpers for readonly block-group accounting and free-space reporting.
- Sysfs code uses the embedded `kobj` and `block_group_kobjs` fields to expose allocation state.
- Tracepoint consumers rely on the generated counter update helpers for consistent reservation and counter transition events.

## Risks

- The comments on `btrfs_reserve_flush_enum` describe deadlock-sensitive call contexts. Passing a stronger flush mode from a transaction context can trigger transaction-commit recursion.
- `btrfs_space_info_used()` asserts the lock is held; using it lockless gives unstable accounting and violates documented locking.
- The generated update helpers clamp underflow to zero after warning. Underflow is still a bug and can mask a lost-accounting path during runtime.
- `BTRFS_SPACE_INFO_SUB_GROUP_MAX` is currently smaller than the number of enum values because it represents non-primary subgroup slots, not enum cardinality. Extending subgroups requires care with array indexing.
- `btrfs_space_info_type_str()` matches exact flag combinations. New space-info flag combinations need updates or diagnostics report `UNKNOWN`.

## Test/Build Signals

- Compile tests should cover tracepoint generation because the update macro depends on `trace_update_*` symbol names.
- Lockdep-enabled tests are useful because several helpers assert `space_info->lock` ownership.
- Space accounting tests should validate `bytes_may_use`, `bytes_pinned`, and `bytes_zone_unusable` update traces and underflow warnings.
- Mixed data+metadata and metadata-remap builds should verify type-string and `btrfs_mixed_space_info()` behavior.
- Zoned builds should cover subgroup use and `bytes_zone_unusable` accounting.
