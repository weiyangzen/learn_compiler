# Research: sources/linux/tools/perf/util/bpf_skel/lock_contention.bpf.c

## Purpose
BPF implementation of lock contention tracing, including wait duration aggregation, optional call stacks, owner-stack tracing, lock-name helper maps, slab cache metadata, and artificial delay injection.

## Important APIs/data structures
- Core maps: `tstamp`, `tstamp_cpu`, `lock_stat`, `stacks`, `task_data`, and filter maps.
- Owner tracing maps: `stack_buf`, `owner_stacks`, `owner_data`, `owner_stat`.
- Symbol/helper maps: `lock_syms`, `slab_caches`, `slab_filter`, and `lock_delays`.
- Programs: `contention_begin`, `contention_end`, `collect_lock_syms`, `end_timestamp`, and optional `slab_cache_iter`.

## Control flow
At contention begin, filters are checked, a timestamp record is allocated, optional owner/current call stacks are captured, and task metadata may be stored. At contention end, the matching timestamp is found, duration is computed, owner stats are updated, an aggregation key is selected by mode, and `lock_stat` is updated. Test-run programs collect special lock symbols and end timestamps; the iterator records slab cache names/ids.

## Dependencies
Depends on lock tracepoint BTF layout, CO-RE field/type checks, ksyms such as `runqueues`, weak kfuncs for task and slab lookup, and userspace rodata/map sizing from `bpf_lock_contention.c`.

## Integration points
Userspace configures filters, aggregation mode, callstack depth, cgroup mode, NUMA addresses, and slab iterator availability, then reads maps into perf lock stats.

## Risks
This is highly kernel-internal and verifier-sensitive. Non-atomic max/min updates can race. Some source excerpts show duplicated tokens around `has_type` and task aggregation braces, so build validation is important for this snapshot. Weak kfunc availability changes behavior.

## Test/build signals
Build must pass BPF verifier for selected map sizes and feature gates. Runtime signals include BSS fail counters and correctness across aggregation modes, owner tracing, slab filters, and cgroup filtering.
