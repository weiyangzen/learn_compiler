# Research: sources/linux/tools/testing/selftests/bpf/benchs/run_bench_bpf_loop.sh

## Purpose
Sweeps `bpf-loop` throughput across loop counts and producer-thread counts.

## Important APIs/data structures
Uses `RUN_BENCH`, `subtitle`, and `summarize_ops` from `run_common.sh`. Loop variables are thread count `t` and BPF loop iteration count `i`.

## Control flow
For each thread count and loop count, it prints a subtitle, runs `$RUN_BENCH -p $t --nr_loops $i bpf-loop`, summarizes throughput and latency, and separates entries with a blank line.

## Dependencies
Requires the common benchmark runner, a registered `bpf-loop` benchmark, and output fields matching `run_common.sh`'s `ops()` regex.

## Integration points
Exercises the benchmark's `--nr_loops` argp path and standard producer count option.

## Risks
Large loop counts with many producers can be slow or rejected by verifier/runtime limits depending on BPF program implementation. Output parsing is fragile to text changes.

## Test/build signals
Success is one summarized throughput/latency line per parameter pair.
