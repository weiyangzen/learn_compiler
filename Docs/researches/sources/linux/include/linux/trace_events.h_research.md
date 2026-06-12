# Research: sources/linux/include/linux/trace_events.h

## Purpose
This header defines the core trace-event infrastructure: event descriptors, ring-buffer commit helpers, event-file state, synthetic/kprobe event command helpers, event filters, and trace iterator formatting contracts.

## Important APIs/data structures
- `struct trace_entry`, `struct trace_iterator`, `struct trace_event`, `struct trace_event_call`, `struct trace_event_file`, `struct trace_event_buffer`, and related field/filter structs model registered events and per-instance files.
- Enums such as `trace_iter_flags`, `print_line_t`, `trace_flag_type`, and `trace_reg` describe iterator state, formatting results, flags, and registration transitions.
- APIs cover event registration, task-info recording, event-buffer reserve/commit, dynamic event refcounts, filter updates, event-file enable/disable, and synthetic/kprobe command generation.
- Macros define event flags, perf permission hooks, histogram polling, dynamic-event command limits, and trace context generation.

## Control flow
Tracepoint or dynamic-event code registers a `trace_event_call`, creates per-instance event files, enables them through registration callbacks, reserves a ring-buffer record, writes event fields, commits or discards the record, then formats it through `trace_seq` and iterator callbacks. Filter and perf hooks can reject or redirect events before commit.

## Dependencies
The header includes ring buffers, trace sequences, per-CPU support, hardirq context helpers, perf events, and tracepoints. It also relies on task, file, list, RCU, and BPF-facing declarations from surrounding kernel headers.

## Integration points
It is a central join point for tracepoints, ftrace instances, tracefs event files, perf trace events, eBPF raw tracepoints, kprobes/kretprobes, hist triggers, and synthetic events.

## Risks
Trace paths are hot and often run in IRQ or recursion-sensitive contexts. Mismanaged dynamic refs can unload active events. Field layout and filter definitions must match emitted records. Context flags, ring-buffer commit order, and event-file enable state are easy sources of races.

## Test/build signals
Signals include building trace events with perf, BPF, kprobes, hist triggers, and dynamic events; registering/unregistering events; enabling/disabling tracefs event files; validating formatted output; and stress testing event emission from IRQ/NMI-like contexts.
