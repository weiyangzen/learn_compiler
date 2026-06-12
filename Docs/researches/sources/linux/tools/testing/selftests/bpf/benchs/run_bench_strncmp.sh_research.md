# Research: sources/linux/tools/testing/selftests/bpf/benchs/run_bench_strncmp.sh

## Purpose
Runs string comparison benchmarks with and without helper use over several comparison lengths.

## Important APIs/data structures
Loops over lengths `1 8 64 512 2048 4095` and modes `no-helper` and `helper`.

## Control flow
For each pair, it runs `$RUN_BENCH --cmp-str-len=$s strncmp-${b}` and summarizes hits/drops with `summarize`.

## Dependencies
Requires `run_common.sh`, the `strncmp-no-helper` and `strncmp-helper` benchmarks, and the `--cmp-str-len` option.

## Integration points
Directly exercises `bench_strncmp.c` argument parsing and benchmark names.

## Risks
Output parsing depends on common hit/drop summary format. Very long comparison lengths can expose verifier or helper behavior changes.

## Test/build signals
Success is twelve summary rows, one per mode and length.
