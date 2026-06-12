# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/global_func_args.c

## Purpose
Validates argument passing and pointer behavior for BPF global functions by checking map-recorded results after executing a CGROUP_SKB program.

## Important APIs/Data Structures
Uses `test_global_func_args.bpf.o`, `bpf_prog_test_load()` with `BPF_PROG_TYPE_CGROUP_SKB`, `bpf_prog_test_run_opts()`, result map `values`, and expected values for NULL pointer, return value, local/global reads and writes, and pointer-to-pointer writes.

## Control Flow
The object is loaded, run once against `pkt_v4`, and `test_global_func_args0()` looks up sequential integer keys in the `values` map and compares each to the table of expected results.

## Dependencies
Requires network helpers for packet data, libbpf object loading, CGROUP_SKB test-run support, and compiled BPF object.

## Integration Points
Exercises verifier and JIT handling of BPF-to-BPF global function arguments and observable map side effects.

## Risks
The userspace expected table must match the BPF object. Any BPF program reordering or added cases requires map key coordination.

## Test/Build Signals
Passing signals include successful load/run with zero retval and exact expected values for all entries in map `values`.
