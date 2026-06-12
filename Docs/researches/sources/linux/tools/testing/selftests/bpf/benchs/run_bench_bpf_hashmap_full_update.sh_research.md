# Research: sources/linux/tools/testing/selftests/bpf/benchs/run_bench_bpf_hashmap_full_update.sh

## Purpose
Runs the `bpf-hashmap-full-update` benchmark with a producer count derived from available CPUs.

## Important APIs/data structures
Sources `run_common.sh` for `RUN_BENCH`; computes `nr_threads` from `/proc/cpuinfo` processor lines minus one.

## Control flow
The script enables strict shell options, calculates producer count, runs `$RUN_BENCH -p $nr_threads bpf-hashmap-full-update`, prints the raw summary, and adds a newline.

## Dependencies
Requires Linux `/proc/cpuinfo`, `expr`, `grep`, `wc`, `sudo ./bench`, and the benchmark name in the bench binary.

## Integration points
This is a thin wrapper around the benchmark runner and inherits warmup/duration/affinity defaults from `run_common.sh`.

## Risks
CPU counting via `grep "processor"` is Linux- and format-specific and may produce zero producers on unusual systems. Raw output is not normalized, so downstream parsing must understand the benchmark's own summary.

## Test/build signals
A successful run exits zero and prints the benchmark output for one full-update run.
