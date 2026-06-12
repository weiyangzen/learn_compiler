# Research: sources/linux/tools/testing/selftests/bpf/benchs/run_bench_htab_mem.sh

## Purpose
Runs the `htab-mem` benchmark for preallocated and normal BPF memory-allocation map modes.

## Important APIs/data structures
Defines local helpers `htab_mem`, `summarize_htab_mem`, and `htab_mem_bench` on top of `run_common.sh`. The use-case list is `overwrite`, `batch_add_batch_del`, and `add_del_on_diff_cpu`.

## Control flow
For each allocation mode, it invokes `$RUN_BENCH htab-mem --use-case $name -p8`, optionally with `--preallocated`, extracts per-producer operation rate, average memory, and peak memory from the final summary, then prints aligned rows.

## Dependencies
Requires `sed`, `tail`, `sudo ./bench`, the `htab-mem` benchmark, and summary strings from `bench_htab_mem.c`.

## Integration points
Directly couples to `bench_htab_mem.c` option names and report wording.

## Risks
Regex extraction fails silently if summary text changes. The `add_del_on_diff_cpu` use case requires an even producer count, satisfied here by `-p8`.

## Test/build signals
Expected output has two headers and three rows per header with operation and memory metrics.
