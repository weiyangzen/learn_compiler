# Research: sources/linux/tools/perf/scripts/python/powerpc-hcalls.py

## Purpose
This script reports PowerPC hypervisor call latency statistics from `powerpc:hcall_entry` and `powerpc:hcall_exit` tracepoints.

## Important APIs and Data Structures
`hcall_table` maps opcodes to symbolic hcall names. `d_enter` stores active entry timestamps by CPU and opcode. `output` aggregates per-opcode total time, count, minimum, and maximum. `hcall_table_lookup` returns symbolic names where available.

## Control Flow
`powerpc__hcall_entry` records the start timestamp for an opcode on a CPU. `powerpc__hcall_exit` matches a recorded entry, computes nanosecond duration, updates aggregate statistics, and deletes the active entry. `trace_end` prints count, min, max, and average latency per opcode.

## Dependencies
It imports perf Python trace utility modules through `PERF_EXEC_PATH` and uses the `nsecs` helper. It is PowerPC tracepoint-specific.

## Integration Points
Perf invokes the `powerpc__hcall_entry` and `powerpc__hcall_exit` callbacks when matching tracepoints are present. Output is a final summary printed at trace end.

## Risks
Matching is keyed only by CPU and opcode, so nested or overlapping identical hcalls on the same CPU would overwrite entry state. Missing entry or exit events are silently ignored. Iteration order over `output` is insertion order, not sorted by latency or count.

## Test and Build Signals
No direct tests exist. Runtime validation requires PowerPC hcall trace data and a final table with plausible nonzero counts and latencies.
