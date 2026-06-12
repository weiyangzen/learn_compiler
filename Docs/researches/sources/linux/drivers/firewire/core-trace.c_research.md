# Research: sources/linux/drivers/firewire/core-trace.c

## Purpose
This file owns FireWire tracepoint instantiation. It defines `CREATE_TRACE_POINTS` before including `<trace/events/firewire.h>` so the trace event storage is emitted exactly once for the FireWire core module.

## Important APIs/Data Structures
There are no functions or private data structures. With `TRACEPOINTS_ENABLED`, it exports GPL tracepoint symbols for `isoc_inbound_single_completions`, `isoc_inbound_multiple_completions`, and `isoc_outbound_completions`.

## Control Flow
The file has compile-time control flow only. Header inclusion expands tracepoint definitions, and optional exports are compiled when tracepoints are enabled.

## Dependencies
It depends on trace event definitions in `<trace/events/firewire.h>` and packet/PHY header helpers included before trace events. It also includes basic Linux types and error helpers.

## Integration Points
Other FireWire core files call `trace_*` helpers emitted by this tracepoint definition unit. The Makefile includes `core-trace.o` in `firewire-core-y`, ensuring one tracepoint owner in the module.

## Risks
Tracepoint definition files are sensitive to duplicate `CREATE_TRACE_POINTS` definitions; adding another owner would cause duplicate symbols. Removing this object from the core link would leave trace calls unresolved. Exporting tracepoints only under `TRACEPOINTS_ENABLED` means consumers must match trace configuration.

## Test/Build Signals
Build `CONFIG_FIREWIRE` with and without tracing support to confirm symbols resolve. Runtime signals are visible FireWire trace events under ftrace/perf trace infrastructure, especially async and isochronous events emitted by the other core files.
