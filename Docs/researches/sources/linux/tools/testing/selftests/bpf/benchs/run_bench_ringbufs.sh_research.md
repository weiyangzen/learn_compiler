# Research: sources/linux/tools/testing/selftests/bpf/benchs/run_bench_ringbufs.sh

## Purpose
Exercises ringbuf and perfbuf benchmarks across consumer implementation, notification, back-to-back, sample-rate, output API, CPU affinity, and producer-count scenarios.

## Important APIs/data structures
Defines `RUN_RB_BENCH="$RUN_BENCH -c1"` and loops over `rb-libbpf`, `rb-custom`, `pb-libbpf`, and `pb-custom`. Uses ringbuf-specific options such as `--rb-sampled`, `--rb-b2b`, `--rb-batch-cnt`, `--rb-sample-rate`, `--rb-use-output`, `--rb-overwrite`, and `--rb-bench-producer`.

## Control flow
Sequential sections print headers and call `summarize` for each benchmark/option combination, including multi-producer sweeps and a producer-only overwrite-mode ringbuf run.

## Dependencies
Requires `run_common.sh`, sudo bench execution, and benchmark names/options implemented by `bench_ringbufs.c`.

## Integration points
It is the main batch harness for the four ring/perf buffer benchmarks and their argp options.

## Risks
Some combinations require exactly one consumer or no consumer as enforced by C validation. Large producer-count sweeps may exceed available CPUs or produce noisy contention results.

## Test/build signals
Success is a series of hit/drop summary lines grouped by printed headers.
