# Research: sources/linux/tools/perf/scripts/python/stat-cpi.py

## Purpose
This perf stat script computes cycles per instruction for each observed CPU/thread at each stat interval.

## Important APIs and Data Structures
Global `data` maps a composite key of time, event, CPU, and thread to `[val, ena, run]`. `times`, `threads`, and `cpus` preserve observed dimensions. Event callbacks normalize kernel, user, and generic cycle/instruction events into `"cycles"` and `"instructions"`.

## Control Flow
Each `stat__cycles*` or `stat__instructions*` callback calls `store`. `stat__interval` iterates observed CPUs and threads for the interval time, reads cycles and instructions, computes CPI when instructions are nonzero, and prints a line. `trace_end` is a no-op with commented alternative batch logic.

## Dependencies
The script relies on perf stat scripting callbacks and Python built-ins only.

## Integration Points
Perf invokes callbacks named after stat events and interval boundaries. The file assumes both cycle and instruction values are available for each CPU/thread/time tuple.

## Risks
`get` indexes directly into `data`; missing cycle or instruction records for a tuple will raise `KeyError`. The `ena` and `run` fields are stored but not used for scaling. Lists preserve insertion but are not sorted.

## Test and Build Signals
No direct test exists. Runtime signal is CPI lines printed during `perf stat record/report` scripting with cycles and instructions enabled.
