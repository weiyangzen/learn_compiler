# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_strncmp.c

## Purpose
Benchmarks string comparison in BPF with and without the BPF string helper for configurable comparison lengths.

## Important APIs/data structures
`struct strncmp_ctx` stores the `strncmp_bench` skeleton. `args.cmp_str_len` is set by `--cmp-str-len`. Two benchmark registrations expose `strncmp-no-helper` and `strncmp-helper`.

## Control flow
Argument parsing validates comparison length. Setup opens and loads the skeleton, writes comparison length into rodata or BSS, attaches either the helper or no-helper program, and producers repeatedly trigger the attached path. Measurement drains BPF hit counters and uses common reporting.

## Dependencies
Uses `strncmp_bench.skel.h`, libbpf program attachment, `bench.h`, argp, and a syscall trigger path from the benchmark framework.

## Integration points
`run_bench_strncmp.sh` invokes both benchmark names for several lengths. The generated BPF skeleton supplies the helper/no-helper program variants.

## Risks
Very short and very long strings exercise different verifier and helper paths; results are sensitive to BPF program implementation and kernel helper behavior. Invalid lengths abort during parsing or validation.

## Test/build signals
Expected output is hits/drop throughput for each length and mode. Build requires the generated strncmp skeleton; runtime setup errors indicate skeleton load or attachment failure.
