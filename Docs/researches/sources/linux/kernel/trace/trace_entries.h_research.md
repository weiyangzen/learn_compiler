# Research: sources/linux/kernel/trace/trace_entries.h

## Purpose
`trace_entries.h` declares the built-in ftrace ring-buffer event record layouts and default print formats through `FTRACE_ENTRY*` macros. It is included by `trace.h` under different macro definitions to generate structs, event-call declarations, and format metadata.

## Important APIs/Data Structures
- Function tracing entries: `function`, `funcgraph_entry`, optional `fgraph_retaddr_entry`, and `funcgraph_exit`.
- Scheduler context entries: `context_switch` and duplicate format `wakeup`.
- Stack and printk entries: `kernel_stack`, `user_stack`, `bprint`, `print`, `raw_data`, and `bputs`.
- MMIO entries: `mmiotrace_rw` and `mmiotrace_map`.
- Profiling and latency entries: `branch`, `hwlat`, `func_repeats`, `osnoise`, and `timerlat`.
- Macros such as `FTRACE_CTX_FIELDS`, `FTRACE_STACK_ENTRIES`, `TRACE_FUNC_SIZE`, `TRACE_FILE_SIZE`, and `FUNC_REPEATS_GET_DELTA_TS()` define shared field groups and decoding helpers.

## Control Flow
The file has no direct runtime execution. The tracing build includes it with macros that either emit C struct definitions, event declarations, or trace event metadata. At runtime, producers reserve ring-buffer records using the corresponding `TRACE_*` type IDs and fill the generated structs. Readers use the generated format and print metadata to decode and display the records.

## Dependencies
The file depends on macro definitions provided by its includer, primarily `trace.h`. Some entries are conditionally compiled by function graph return address/value options, function tracer/perf registration, and tracing feature configs.

## Integration Points
- `enum trace_type` in `trace.h` must match the IDs used here.
- `trace_assign_type()` in `trace.h` must understand the generated structs for safe trace entry casting.
- `trace_branch.c` uses the `branch` entry layout.
- `trace_event_perf.c` registers perf function tracing through the `function` entry's registration callback.
- User-space trace tooling reads format files generated from these entries.

## Risks
- Field layout changes are visible through tracefs format files and can break parsers.
- The same file is macro-expanded in multiple contexts; new entries must be valid for all macro definitions.
- Packed graph entries and dynamic arrays require careful alignment and size calculations.
- Duplicate entries such as `wakeup` share a struct with another event, so print formats can diverge while storage remains common.

## Test/Build Signals
- A full tracing build validates all macro expansion modes.
- Runtime tests should inspect tracefs `events/ftrace/*/format` files and verify records decode correctly for function, graph, stack, branch, hwlat, osnoise, and timerlat events.
- Perf function trace tests should confirm the `function` entry's perf registration hook remains valid.
