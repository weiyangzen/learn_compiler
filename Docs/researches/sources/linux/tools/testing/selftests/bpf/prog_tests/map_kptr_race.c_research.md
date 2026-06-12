# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/map_kptr_race.c

## Purpose
Regression tests for kptr reference leaks during map teardown races. It verifies hash, percpu hash, and socket local-storage map free paths drop references correctly.

## Important APIs/data structures
Uses `map_kptr_race.skel.h`, `bpf_map_get_info_by_fd` to get map IDs, `bpf_program__attach()` for fentry/fexit watcher programs, `kern_sync_rcu()`, and BSS fields `target_map_id`, `map_freed`, `num_of_refs`, and `sk_ls_leak_done`.

## Control flow
Each leak subtest creates a skeleton that stashes references, records the target map ID, then creates a watcher skeleton that attaches to map free/put functions. The original skeleton is destroyed, RCU is synchronized, and the watcher spins until `map_freed` is set. It then checks the final refcount. The socket local-storage variant creates an IPv6 TCP connection to trigger the BPF path before watching `sk_map_free`.

## Dependencies
Requires tracing attachment to kernel map-free functions, kptr map support, RCU sync, packet fixtures, and local IPv6 networking for the socket-storage case.

## Integration points
Integrates BPF tracing, map lifecycle, and socket local storage to catch race-induced ref leaks.

## Risks
The watcher spins until a BSS flag changes; if the free hook never fires, the test can hang under broken behavior. Per-CPU test caps `nr_cpus` at 16 in rodata to bound BPF-side work.

## Test/build signals
A pass requires `map_freed == 1` and `read_refs() == 2` for all three map families.
