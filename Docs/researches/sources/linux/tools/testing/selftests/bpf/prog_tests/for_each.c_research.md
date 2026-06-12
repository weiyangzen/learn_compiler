# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/for_each.c

## Purpose
Tests `bpf_for_each_map_elem` behavior for hash, array, per-CPU, multi-map selection, key immutability, and map modification during iteration.

## Important APIs/Data Structures
Uses generated skeletons for hash, array, write-key rejection, multi-map, and hash-modify cases; `bpf_map__update_elem()`, `bpf_map__lookup_elem()`, per-CPU value buffers sized by `bpf_num_possible_cpus()`, and packet test-run options over `pkt_v4`.

## Control Flow
Each subtest loads its skeleton, populates maps, runs a packet-access program with `bpf_prog_test_run_opts()`, and validates BSS counters or map state. The write-key subtest expects skeleton load failure.

## Dependencies
Depends on network helper packet data, libbpf skeletons, map APIs, per-CPU map layout, and verifier support for map-element iteration.

## Integration Points
Connects BPF iterator helper semantics with common map types and selftest packet execution, including verifier enforcement that callback keys are read-only.

## Risks
Per-CPU expectations depend on current CPU index reported by the BPF program. Mutation during iteration can expose kernel behavior changes in hash-map traversal semantics.

## Test/Build Signals
Passing signals include expected totals, element counts, failed lookup for deleted hash key, correct per-CPU value, expected load rejection for key writes, and clean success for hash modification.
