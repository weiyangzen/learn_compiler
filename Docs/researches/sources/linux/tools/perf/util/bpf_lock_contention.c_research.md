# Research: sources/linux/tools/perf/util/bpf_lock_contention.c

## Purpose
Drives the lock-contention BPF skeleton from userspace, configures filters and aggregation, resolves lock names, reads BPF maps, and converts them into perf lock statistics.

## Important APIs/data structures
- Global `lock_contention_bpf *skel`, `has_slab_iter`, and `slab_hash` track BPF state and slab-cache metadata.
- Main APIs are `lock_contention_prepare`, `lock_contention_start`, `lock_contention_stop`, `lock_contention_read`, `pop_owner_stack_trace`, and `lock_contention_finish`.
- Uses shared BPF structs from `lock_data.h`: `contention_key`, `contention_data`, `tstamp_data`, and slab/owner records.

## Control flow
Prepare loads the kernel map, opens the skeleton, sizes maps based on callstack, owner tracing, filters, and aggregation mode, resolves symbol filters/delays to addresses, detects slab iterator and NUMA symbols through BTF, loads/attaches, populates filter maps, and runs the optional slab iterator. Start/stop toggles BPF collection and records an end timestamp. Read accounts unfinished timestamp entries, optionally runs a BPF symbol collector, walks `lock_stat`, resolves names by aggregation mode, merges into lock stats, and attaches call stacks when requested.

## Dependencies
Depends on perf cgroup, machine/map/symbol/thread helpers, lock-contention data structures, libbpf, vmlinux BTF, bpffs/sysfs, and generated `lock_contention.skel.h`.

## Integration points
Feeds the existing perf lock report structures through `lock_stat_find*` and `match_callstack_filter`. Uses machine kernel symbols for address filters and display names, and cgroup trees for cgroup aggregation.

## Risks
High kernel-version sensitivity: BTF, iterator availability, slab names, NUMA symbols, and lock internals may vary. Some attachment errors are not checked after `lock_contention_bpf__attach()`. Slab hash and BTF lifetime must be cleaned exactly once. Owner/callstack maps can be large and verifier-sensitive.

## Test/build signals
Useful signals include BTF load/detection messages, skeleton load failures, filter map population errors, BPF fail counters (`task_fail`, `stack_fail`, `time_fail`, `data_fail`), and validation of aggregation by caller/task/address/cgroup.
