# Research: sources/linux/block/blk-cgroup-rwstat.c

## Purpose
This file implements the out-of-line support functions for the legacy blkcg read/write statistics helpers. It initializes and destroys the per-CPU counters, prints formatted statistics for a block-cgroup policy datum, and computes recursive sums across a blkcg subtree.

## Important APIs/Data Structures
- `blkg_rwstat_init()` allocates and initializes the `percpu_counter` array inside a `struct blkg_rwstat`.
- `blkg_rwstat_exit()` tears those counters down.
- `__blkg_prfill_rwstat()` formats one sampled `struct blkg_rwstat_sample` into `seq_file` output with Read/Write/Sync/Async/Discard/Total lines.
- `blkg_prfill_rwstat()` is the convenience wrapper that reads a `struct blkg_rwstat` at an offset inside policy data and prints it.
- `blkg_rwstat_recursive_sum()` walks a `blkcg_gq` subtree and accumulates the online descendants' counters, including `aux_cnt`.

## Control Flow
Initialization is simple: `blkg_rwstat_init()` calls `percpu_counter_init_many()` for all `BLKG_RWSTAT_NR` slots and zeros the corresponding `aux_cnt` atomics. When a policy wants to report stats, it typically samples counters with `blkg_rwstat_read()` from the header and then either calls `blkg_prfill_rwstat()` or directly invokes `__blkg_prfill_rwstat()` to emit device-prefixed lines to a `seq_file`. Hierarchical reporting uses `blkg_rwstat_recursive_sum()`, which requires the queue lock, walks descendants with `blkg_for_each_descendant_pre`, skips offline groups, resolves the target `struct blkg_rwstat` from either a policy datum or the `blkcg_gq` itself, and sums both per-CPU and aux counts into the caller-supplied sample.

## Dependencies
The file depends entirely on `blk-cgroup-rwstat.h`, which in turn depends on `blk-cgroup.h`. It therefore uses blkcg policy data objects, descendant iteration macros, queue locking rules, `seq_file`, and `percpu_counter` / `atomic64_t` infrastructure.

## Integration Points
BFQ and any older blkcg policy code that still uses `struct blkg_rwstat` rely on this file for initialization, teardown, printing, and subtree aggregation. The printing helpers integrate with blkcg cgroup-file callbacks by generating per-device lines keyed by `blkg_dev_name()`.

## Risks
The recursive sum path explicitly depends on the queue lock to make online/offline tests meaningful; callers that ignore that contract can report partially destroyed blkgs. The comment also marks the whole helper family as legacy and not for new code, which is a maintenance signal that future block-cgroup work may not exercise these paths heavily.

## Test/Build Signals
Build signals include the exported GPL symbols for init/exit/print/sum helpers and successful compilation of the descendant-iteration macros from `blk-cgroup.h`. Runtime signals are correctly formatted `seq_file` output per device and consistent subtree sums that include dead-child carryover via `aux_cnt`.
