# Research: sources/linux/tools/testing/selftests/bpf/benchs/run_bench_rename.sh

## Purpose
Runs rename overhead benchmarks for base and BPF attachment variants.

## Important APIs/data structures
Iterates over `base`, `kprobe`, `kretprobe`, `rawtp`, `fentry`, and `fexit`, constructing names as `rename-$i`.

## Control flow
For each variant, it runs `sudo ./bench -w2 -d5 -a rename-$i`, takes the final line, strips parenthesized and leading fields with `cut`, and prints an aligned summary.

## Dependencies
Requires sudo, the bench binary, and the six rename benchmark registrations in `bench_rename.c`.

## Integration points
The option set is fixed by benchmark names and common runner flags rather than script-local arguments.

## Risks
Summary extraction depends on spaces and parentheses in the common report format. It assumes the current directory contains `./bench`.

## Test/build signals
Success is six aligned rows of summarized throughput values.
