# Research: sources/linux/tools/perf/util/bpf_skel/lock_data.h

## Purpose
Defines shared data structures and constants used by lock contention BPF programs and userspace readers.

## Important APIs/data structures
- `owner_tracing_data`, `tstamp_data`, `contention_key`, `contention_task_data`, `contention_data`, and `slab_cache_data`.
- Aggregation enum `lock_aggr_mode` and special lock enum `lock_class_sym`.
- Flag masks identify mmap/sighand locks, slab cache ids, and lock type bits.

## Control flow
No executable flow; structures define map key/value ABI between BPF and userspace.

## Dependencies
Uses Linux integer typedefs supplied by included build context.

## Integration points
Included by `lock_contention.bpf.c` and `bpf_lock_contention.c` so both sides agree on map layouts and flag meanings.

## Risks
Any field or flag change is an ABI change for generated skeleton users. Slab id bit allocation limits available encoded slab cache ids.

## Test/build signals
Compile-time inclusion on both sides is the primary guard; runtime map decoding validates structure compatibility.
