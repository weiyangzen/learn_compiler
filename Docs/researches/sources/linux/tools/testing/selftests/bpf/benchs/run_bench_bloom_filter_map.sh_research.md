# Research: sources/linux/tools/testing/selftests/bpf/benchs/run_bench_bloom_filter_map.sh

## Purpose
Runs bloom filter map benchmark sweeps and compares hash maps with and without bloom filtering.

## Important APIs/data structures
Sources `run_common.sh` for `RUN_BENCH`, `header`, `subtitle`, `summarize`, `summarize_percentage`, and `summarize_total`. Uses nested shell loops over value size, thread count, hash-function count, and entry count.

## Control flow
The first section runs lookup, update, and false-positive tests for many parameter combinations. The second section fixes throughput comparison to eight producer threads and runs `hashmap-without-bloom` and `hashmap-with-bloom`.

## Dependencies
Requires `bash`, `sudo ./bench`, the benchmark names registered in the bench binary, and the common output parsing helpers.

## Integration points
It is a reporting harness over existing `bloom-*` and `hashmap-*` benchmark names and expects their final lines to include total operations or percentage fields matching `run_common.sh` regexes.

## Risks
The full Cartesian sweep is large and can take significant time. Any change to benchmark output text breaks summarization. It assumes execution from the selftests BPF directory where `./benchs/run_common.sh` and `./bench` exist.

## Test/build signals
Success is a formatted table of operation rates and false-positive percentages without shell `set -e` aborts.
