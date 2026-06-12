# Research: sources/linux/block/blk-cgroup-rwstat.h

## Purpose
This header defines the legacy blkcg read/write statistics abstraction. It declares the counter layout, the sample type, inline update and read helpers, and the out-of-line reporting and aggregation APIs implemented in `blk-cgroup-rwstat.c`.

## Important APIs/Data Structures
- `enum blkg_rwstat_type` defines the tracked dimensions: Read, Write, Sync, Async, Discard, and the total slot count.
- `struct blkg_rwstat` contains per-CPU counters for each dimension plus `aux_cnt` atomics that hold contributions from dead children for recursive reporting.
- `struct blkg_rwstat_sample` is the snapshot form used for printing and subtree summation.
- `blkg_rwstat_add()` updates direction and sync/async buckets from a request opcode and value.
- `blkg_rwstat_read()`, `blkg_rwstat_total()`, `blkg_rwstat_reset()`, and `blkg_rwstat_add_aux()` provide the main inline sampling and maintenance helpers.
- The header declares `blkg_rwstat_init()`, `blkg_rwstat_exit()`, `blkg_prfill_rwstat()`, and `blkg_rwstat_recursive_sum()` for the non-inline pieces.

## Control Flow
Callers initialize a `struct blkg_rwstat` once, then update it on each I/O event by calling `blkg_rwstat_add()`, which chooses the direction bucket from `opf` and separately charges the sync or async bucket. When stats need to be reported locally, callers sample the per-CPU counters with `blkg_rwstat_read()` or use `blkg_rwstat_total()`. For hierarchy teardown, `blkg_rwstat_add_aux()` folds a child's live counts and its accumulated aux counts into a parent aux bucket so recursive reads still include removed descendants. Reset paths zero both the per-CPU and aux counters.

## Dependencies
The header includes `blk-cgroup.h`, so it inherits the blkcg type system, request op helpers such as `op_is_write()` and `op_is_sync()`, and the `BLKG_STAT_CPU_BATCH` constant. It also depends on the generic `percpu_counter` and `atomic64_t` APIs available through those includes.

## Integration Points
This header is consumed by blkcg policy code, especially BFQ's per-group statistics structures in `bfq-iosched.h`. The inline helpers let policies update stats cheaply on hot paths, while the declared printing and recursive-sum helpers connect those counters to cgroup reporting code.

## Risks
The design intentionally keeps per-CPU drift and delayed aggregation, so instantaneous reads are approximate rather than globally serialized. The split between local counters and `aux_cnt` also means callers must understand whether they want local or recursive semantics; mixing those paths can double-count or under-count removed descendants.

## Test/Build Signals
Build signals include successful inclusion from blkcg policy headers and correct resolution of the inline `op_is_*` helpers and `BLKG_STAT_CPU_BATCH`. Runtime signals are plausible per-device read/write/sync/async/discard counts and stable totals after children are removed thanks to `aux_cnt` carryover.
