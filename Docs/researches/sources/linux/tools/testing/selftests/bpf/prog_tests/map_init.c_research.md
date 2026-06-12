# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/map_init.c

## Purpose
Ensures per-CPU hash and LRU per-CPU hash map values are zero-initialized when entries are reused by BPF-side inserts. It catches stale per-CPU value leakage.

## Important APIs/data structures
Uses `test_map_init.skel.h`, aligned `pcpu_map_value_t`, constants `TEST_VALUE` and `FILL_VALUE`, `bpf_num_possible_cpus()`, and trace-triggered `prog_run_insert_elem()`.

## Control flow
The setup helper configures the skeleton map type and max entries, loads it, and optionally prepopulates entries with `FILL_VALUE` on all CPUs. The non-LRU test deletes key `1`, triggers the BPF program to reinsert it with `TEST_VALUE`, then checks only one CPU has that value and all others are zero. The LRU test fills two entries, triggers insertion of key `3`, and checks the reused slot is initialized the same way.

## Dependencies
Requires more than one possible CPU, the generated skeleton, and trace attach via `SYS_getpgid`.

## Integration points
Targets kernel per-CPU map allocation/reuse paths reached from BPF map-update helpers.

## Risks
The test skips on single-CPU systems. It assumes the BPF program updates only the current CPU value, so the expected nonzero CPU count is exactly one.

## Test/build signals
Passing signals are successful map lookup after BPF insert and exactly one per-CPU value equal to `0x1234`, with all other CPU slots zero.
