# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_lpm_trie_map.c

## Purpose
Provides a suite of LPM trie map benchmarks for noop, baseline, lookup, insert, update, delete, and free operations over dense key ranges.

## Important APIs/data structures
`args` holds `nr_entries`, `prefixlen`, and random access mode. `struct trie_key *keys` and `__u32 *vals` back batch map operations. `ctx.bench` owns the `lpm_trie_bench` skeleton. The file registers seven `struct bench` instances and uses operation codes from `progs/lpm_trie.h`.

## Control flow
Validation requires no consumers, a positive entry count, sufficient prefix length, and single-producer constraints for insert/delete/free. Setup attaches the BPF program, allocates dense keys, optionally fills the map, and sets the BPF operation. Producers execute `bpf_prog_test_run_opts`; return codes can request map reinitialization for insert/delete. Free benchmarks use a separate producer path and custom fractional-second reporting.

## Dependencies
Uses libbpf batch update/delete APIs, BPF test-run APIs, generated `lpm_trie_bench` and `lpm_trie_map` skeletons, Ethernet header sizing for dummy input, and common benchmark reporting types.

## Integration points
The benchmark names are exposed to the central `bench` binary. BPF-side state in BSS controls operation selection and records hit counts and duration.

## Risks
Dense tries with no gaps intentionally stress worst-case behavior and may not represent sparse production tries. Batch map operations can fail due to memory or kernel limits. `1UL << prefixlen` must be safe for the target width and prefix values.

## Test/build signals
Successful runs produce operation-rate or duration summaries. Build requires the trie skeletons and LPM trie BPF headers; runtime errors are printed when BPF test-run returns negative or unexpected codes.
