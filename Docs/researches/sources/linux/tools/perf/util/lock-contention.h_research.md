# Research: sources/linux/tools/perf/util/lock-contention.h

## Purpose
`lock-contention.h` defines the shared data model and public helpers for perf lock contention analysis. It covers user filters, per-lock statistics, per-thread lock sequence state, BPF collection hooks, and fallback stubs when BPF skeleton support is not built.

## Important APIs/Data Structures
- `struct lock_filter` stores type, address, symbol, cgroup, and slab filters.
- `struct lock_stat` stores lock identity, call stack, acquisition/contention counters, read/try flags, wait-time aggregates, and sorting state.
- `struct lock_seq_stat` tracks one lock acquisition sequence through `SEQ_STATE_*` values.
- `struct thread_stat` groups per-thread lock sequences.
- `struct lock_contention` is the high-level collection context tying evlist, target, machine, BPF state, filters, delays, cgroups, aggregation mode, and failure counts together.
- `lock_contention_prepare/start/stop/read/finish()` are real BPF hooks under `HAVE_BPF_SKEL` and no-op stubs otherwise.

## Control Flow
The header establishes the expected lock-event lifecycle: acquire, optional contended, acquired, and release transitions are represented by `SEQ_STATE_*`. Runtime implementations use `lock_stat_findnew()` to aggregate by lock address and `lock_contention_*()` to manage BPF-backed collection.

## Dependencies
- Uses Linux list and rbtree primitives.
- Forward-declares `evlist`, `machine`, `target`, and `option` to avoid pulling in heavy headers.
- Imports lock flag constants from kernel trace-event semantics.

## Integration Points
- Included by `lock-contention.c` for generic parsing/filter/stat helpers.
- Included by lock reporting and BPF skeleton code to share the same `struct lock_contention` context.
- Integrates with `machine` symbol resolution through `match_callstack_filter()`.

## Risks
- Constants such as `MAX_LOCK_DEPTH`, `LCB_F_*`, and sequence states mirror kernel concepts and can drift if tracepoint contracts change.
- The no-op BPF stubs return success, so callers must not assume a successful prepare/start means BPF collection was actually available.
- `struct lock_stat` combines `nr_readlock` and `flags` in a union; consumers must use the field matching their aggregation mode.

## Test/Build Signals
- Build coverage must include both `HAVE_BPF_SKEL` and non-BPF configurations.
- ABI-sensitive tests should validate lock flag interpretation against kernel trace events.
- Aggregation tests should exercise state transitions and wait-time accumulation using the defined sequence constants.
