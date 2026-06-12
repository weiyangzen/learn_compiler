# Research: sources/llvm-project/compiler-rt/lib/fuzzer/scripts/unbalanced_allocs.py

## Purpose

`unbalanced_allocs.py` post-processes libFuzzer `-trace_malloc=2` output and prints allocations or frees that are unbalanced within each fuzzer run.

## Important APIs and Data Structures

- Command-line option `--skip` ignores an initial number of runs.
- Global `_skip` controls suppression of early output.
- `ProcessFile()`, `ProcessRun()`, `ProcessMalloc()`, `ProcessFree()`, and `ProcessStack()` parse trace lines.
- `allocs` is a dictionary from allocation address to the malloc line and captured stack.

## Control Flow

The script reads stdin line by line. A `MallocFreeTracer: START` line starts a scoped allocation map. `MALLOC[` records add addresses and stacks; `FREE[` records remove matching addresses or print unbalanced frees. At `MallocFreeTracer: STOP`, remaining allocations are printed as unbalanced unless skipped, then parsing continues with the next run.

## Dependencies

The script depends only on Python 3 standard modules `argparse` and `sys`. Its input format is produced by libFuzzer's malloc/free tracer in `FuzzerLoop.cpp`.

## Integration Points

It is intended for shell pipelines such as `my_fuzzer -trace_malloc=2 -runs=10 2>&1 | unbalanced_allocs.py -skip=5`, helping investigate leak-like behavior reported by libFuzzer.

## Risks

The parser assumes exact line prefixes and address placement; format changes in trace output would break it. It asserts that a malloc address is not already active. `_skip` is initialized to `skip + 1`, so users must understand that the first observed run is also consumed before printing starts.

## Test and Build Signals

Signals include correct identification of unmatched frees, correct printing of leftover malloc stacks at run end, and no output for balanced allocation/free pairs after the configured skip period.
