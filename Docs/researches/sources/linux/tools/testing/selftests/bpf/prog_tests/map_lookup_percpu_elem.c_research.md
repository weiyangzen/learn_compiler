# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/map_lookup_percpu_elem.c

## Purpose
Tests BPF lookup of per-CPU map elements by summing values across all CPUs for multiple map types.

## Important APIs/data structures
Uses `test_map_lookup_percpu_elem.skel.h`, rodata `my_pid` and `nr_cpus`, BSS outputs for array/hash/LRU sums, and maps `percpu_array_map`, `percpu_hash_map`, and `percpu_lru_hash_map`.

## Control flow
The host allocates a per-CPU buffer with value `i` for CPU `i`, computes the arithmetic sum, loads and attaches the skeleton, updates all three per-CPU maps at key zero, triggers the program with `SYS_getuid`, detaches it, and checks all three BSS sums.

## Dependencies
Requires libbpf possible CPU count, generated skeleton, per-CPU map support, and syscall trigger attachment.

## Integration points
Validates BPF helper behavior for per-CPU element lookup across array, hash, and LRU hash map implementations.

## Risks
Buffer sizing must match `libbpf_num_possible_cpus()`. The BPF program is filtered by current pid through rodata, so incorrect pid setup would suppress updates.

## Test/build signals
Passing signals are successful map updates and BSS sums equal to `(nr_cpus - 1) * nr_cpus / 2` for all three map types.
