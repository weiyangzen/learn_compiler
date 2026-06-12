# Research: sources/linux/tools/testing/selftests/bpf/benchs/run_bench_local_storage.sh

## Purpose
Runs local-storage cache and hash-map control benchmarks across map and key counts.

## Important APIs/data structures
Uses `header`, `subtitle`, and `summarize_local_storage` from `run_common.sh`, but calls `./bench` directly for local-storage tests.

## Control flow
The first section varies hash-map keys for `local-storage-cache-hashmap-control`. The second section varies local-storage map count for sequential and interleaved get tests.

## Dependencies
Requires `./bench`, registered local-storage benchmark names, and summary output containing hits throughput, hits latency, and important hits throughput.

## Integration points
Mirrors the options exported by `bench_local_storage.c`: `--nr_maps` and `--hashmap_nr_keys_used`.

## Risks
Direct `./bench` calls bypass `RUN_BENCH` defaults such as sudo/warmup/duration settings. Large hash-map key counts can make setup expensive.

## Test/build signals
Success is a pair of formatted local-storage metric lines for each local-storage map count and one control line for each hash key count.
