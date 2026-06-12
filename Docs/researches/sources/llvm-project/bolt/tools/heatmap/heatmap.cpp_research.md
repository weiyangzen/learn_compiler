# Research: sources/llvm-project/bolt/tools/heatmap/heatmap.cpp

## Purpose
This source implements `llvm-bolt-heatmap`, which reads a binary and sampled profile and emits code heatmap information.

## Important APIs/data structures
It uses `HeatmapCategory`, `BoltOutputCategory`, `opts::PerfData`, `opts::HeatmapMode`, `opts::AggregateOnly`, `opts::HeatmapOutput`, `RewriteInstance`, and LLVM object loading.

## Control flow
`main` parses options, requires `-perfdata`, sets exclusive heatmap mode and aggregate-only behavior, defaults output to stdout, initializes targets, loads an ELF binary, attaches the perf profile to a `RewriteInstance`, and runs it.

## Dependencies
It depends on BOLT rewrite/profile command-line infrastructure, LLVM target initialization, object readers, file-system checks, and support error handling.

## Integration points
The heatmap tool reuses BOLT aggregation and rewrite machinery but changes global options so `RewriteInstance::run` produces heatmap-oriented output rather than an optimized binary.

## Risks
Only ELF inputs are accepted. Output defaults to `-`, so consumers must account for stdout. Instrumentation profiles are not supported according to the help text.

## Test/build signals
Runtime errors are emitted for missing `-perfdata`, missing input binary, invalid profile, or non-ELF inputs.
