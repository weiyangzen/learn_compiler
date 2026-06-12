# Research: sources/linux/block/bfq-cgroup.c

## Purpose
This file implements BFQ's blk-cgroup integration. It connects BFQ queues and entities to cgroup hierarchy objects, maintains per-group accounting and optional debug statistics, supports weight configuration interfaces, and reparents active queues when groups go offline.

## Important APIs/Data Structures
- Statistics helpers: `bfq_stat_*`, `bfqg_stats_*`, and `blkg_prfill_stat` manage per-cgroup counters and timing metrics when `CONFIG_BFQ_CGROUP_DEBUG` is enabled.
- Hierarchy conversion helpers: `pd_to_bfqg`, `bfqg_to_blkg`, `blkg_to_bfqg`, `bfqg_parent`, and `bfqq_group`.
- Lifecycle hooks: `bfq_cpd_alloc/free`, `bfq_pd_alloc/init/free/reset_stats/offline`, and `bfq_create_group_hierarchy`.
- Migration APIs: `bfq_bio_bfqg`, `bfq_bfqq_move`, `bfq_bic_update_cgroup`, `bfq_end_wr_async`.
- Policy objects and interfaces: `blkcg_policy_bfq`, `bfq_blkcg_legacy_files[]`, and `bfq_blkg_files[]`.

## Control Flow
- When debug stats are enabled, the top of the file updates queued, merged, service-time, wait-time, idle-time, empty-time, and average-queue-size counters as BFQ activity changes.
- Under `CONFIG_BFQ_GROUP_IOSCHED`, allocation hooks create per-cgroup BFQ data, initialize entity weights from `bfq_group_data`, and wire each group into BFQ's private scheduling hierarchy.
- `bfq_bio_bfqg` walks up the blkcg hierarchy until it finds an online BFQ policy node, falling back to the root group.
- `bfq_bic_update_cgroup` detects per-process cgroup movement by comparing blkcg serial numbers, then links new groups and migrates or detaches sync/async queues through `__bfq_bic_change_cgroup`.
- `bfq_pd_offline` is the key teardown path: it locks the scheduler, reparents active or in-service leaf queues to the root group, flushes idle trees, releases async queues, and then transfers accumulated stats to the parent so recursive accounting still works after offlining.
- Weight-setting paths parse cgroup file writes, validate ranges, and update `entity.new_weight` with a write barrier before flagging `prio_changed`.
- If group scheduling is disabled, the file compiles stubbed single-group behavior instead.

## Dependencies
- Depends on the cgroup block layer (`blkcg`, `blkg`, `cftype`, rwstats), BFQ internal types from `bfq-iosched.h`, and BFQ scheduler tree helpers from `elevator.h`.
- Build and code shape are controlled by `CONFIG_BFQ_GROUP_IOSCHED` and `CONFIG_BFQ_CGROUP_DEBUG`, which come from `block/Kconfig.iosched`.
- Uses scheduler locking (`bfqd->lock`, queue locks) and cgroup object lifetime rules extensively.

## Integration Points
- Registers `blkcg_policy_bfq`, which is BFQ's formal integration point with the blk-cgroup framework.
- Exposes cgroup control/stat files such as `bfq.weight`, `bfq.weight_device`, and multiple recursive/non-recursive stat views.
- Interacts directly with live BFQ queues, queue merges, async queue pools, and root-group fallback behavior.
- The file is included in the BFQ composite object through `block/Makefile`.

## Risks
- Queue migration and cgroup offlining are concurrency-sensitive; incorrect refcounting or stale hierarchy pointers would lead to use-after-free or scheduler corruption.
- Stats transfer on offline is lossy for I/O completing after the transfer point, which the comments explicitly accept.
- Weight updates cross lock domains and rely on `smp_wmb()` before setting `prio_changed`; weakening that ordering could expose inconsistent scheduling parameters.
- The code has many compile-time variants, so less-used combinations like debug-disabled or group-disabled builds need separate coverage.

## Test/Build Signals
- Build signals include successful compilation under the relevant `CONFIG_BFQ_GROUP_IOSCHED` and `CONFIG_BFQ_CGROUP_DEBUG` permutations.
- Runtime validation should cover cgroup creation/destruction, process migration across cgroups, weight changes, recursive stat reporting, and group teardown while queues remain active.
- Presence and behavior of the exported cgroup files are a direct integration signal that the policy hooks are active.
