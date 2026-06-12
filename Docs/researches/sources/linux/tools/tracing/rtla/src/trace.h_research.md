# Research: sources/linux/tools/tracing/rtla/src/trace.h

## Purpose
`trace.h` declares the tracefs abstraction used by RTLA tools. It centralizes the shape of trace instances and optional event enablement records.

## Important APIs/Data Structures
`struct trace_events` is a linked-list node for one system or system:event selector plus optional filter and trigger strings and enabled-state flags. `struct trace_instance` stores the tracefs instance pointer, TEP handle, trace sequence, missed-event count, and processed-event count.

## Control Flow
The header only declares control operations. Users initialize a `trace_instance`, optionally allocate and link `trace_events`, enable them before tracing, run a collection loop, then disable/destroy events and destroy the trace instance.

## Dependencies
It includes tracefs and `stddef.h`. Callers also need libtraceevent types because callbacks reference `tep_event` and `tep_record`.

## Integration Points
Timerlat and osnoise command implementations embed `struct trace_instance` inside tool state and use `struct trace_events` for repeated `-e`, `--filter`, and `--trigger` options.

## Risks
The header exposes mutable list nodes and raw ownership. Callers must not free filter/trigger strings directly after passing them here. The declaration of `get_trace_seq()` has no implementation in this file subset, so users should verify linkage from the wider RTLA code before adding calls.

## Test/Build Signals
Compilation validates tracefs headers and ABI types. Runtime behavior is validated through the `trace.c` users in RTLA commands rather than standalone unit tests.
