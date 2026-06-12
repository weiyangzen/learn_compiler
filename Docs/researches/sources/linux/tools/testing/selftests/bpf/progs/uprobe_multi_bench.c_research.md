# Research: sources/linux/tools/testing/selftests/bpf/progs/uprobe_multi_bench.c

## Purpose
This minimal benchmark program provides a wildcard `uprobe.multi` handler for measuring multi-uprobe trigger overhead.

## Important APIs and Data Structures
The only BPF entry point is `uprobe_bench`, attached to `uprobe.multi/./uprobe_multi:uprobe_multi_func_*`. There are no maps or global counters in this object.

## Control Flow
Every matched user function entry invokes `uprobe_bench`, which immediately returns zero. This isolates attachment dispatch overhead from BPF payload cost.

## Dependencies
It depends on BPF tracing headers and a benchmark executable exposing `uprobe_multi_func_*` symbols at `./uprobe_multi`.

## Integration Points
The benchmark driver attaches the program to many matching user symbols and measures trigger cost externally.

## Risks
Because the program does no accounting, all measurement must come from the benchmark harness. Symbol path mismatch prevents attachment.

## Test/Build Signals
Successful build and attachment to the wildcard uprobe set are the primary signals.
