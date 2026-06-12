# Research: sources/linux/tools/testing/selftests/bpf/benchs/run_common.sh

## Purpose
Provides shared shell helpers for running BPF benchmarks and summarizing their text output.

## Important APIs/data structures
Defines `RUN_BENCH="sudo ./bench -w3 -d10 -a"` plus functions `header`, `subtitle`, `hits`, `drops`, `percentage`, `ops`, `local_storage`, `total`, and multiple `summarize*` wrappers.

## Control flow
Caller scripts source this file, execute benchmark commands, and pass raw output to summarizers. The helpers keep the final line with `tail -n1`, extract metrics using `sed -E`, and print aligned labels.

## Dependencies
Requires bash, sudo, `./bench`, `sed`, `tail`, and benchmark output formats containing specific tokens such as `hits`, `drops`, `Percentage`, `throughput`, `latency`, and `total operations`.

## Integration points
Used by most `run_bench_*.sh` scripts in this file set as the common execution and formatting layer.

## Risks
The parsing strategy is intentionally lightweight but fragile; any report wording change can produce misleading unparsed strings. `RUN_BENCH` hardcodes sudo, warmup, duration, and affinity defaults for all consumers.

## Test/build signals
Shell-level success is visible when sourced scripts produce formatted summaries instead of raw unparsed benchmark lines or aborted pipelines.
