# Research: sources/linux/kernel/trace/trace_uprobe.c

## Purpose

`trace_uprobe.c` implements dynamic tracing events backed by uprobes and uretprobes. It parses tracefs `uprobe_events` commands, creates `trace_uprobe` objects, registers them as dynamic trace events, records user-space instruction hits, and exposes both trace and perf/BPF delivery paths.

## Important APIs/Data Structures

- `struct trace_uprobe` binds a dynamic event, `struct uprobe_consumer`, file path, offset, optional reference-counter offset, hit counters, and `struct trace_probe`.
- `trace_uprobe_ops` plugs create/show/free/match behavior into the dynamic event framework.
- `trace_uprobe_create()`, `register_trace_uprobe()`, and `unregister_trace_uprobe()` manage event lifecycle.
- `uprobe_dispatcher()` and `uretprobe_dispatcher()` are the uprobe callbacks.
- `struct uprobe_cpu_buffer` provides per-CPU staging for fetched probe arguments.
- Perf integration is provided by `uprobe_perf_open()`, `uprobe_perf_close()`, `uprobe_perf_func()`, and `bpf_get_uprobe_info()`.

## Control Flow

A write to `uprobe_events` is parsed by `trace_parse_run_command()` and `__trace_uprobe_create()`. The parser validates command type, path, offset, `%return`, optional reference counter offset, event/group name, and fetch arguments. It then allocates a `trace_uprobe`, initializes fetch instructions and print format, validates reference-counter consistency, and registers or appends the probe to an existing event.

Enabling an event calls `probe_event_enable()`, which links the trace file or perf profile flag, allocates per-CPU buffers on first use, and registers each underlying uprobe. On a hit, the dispatcher increments hit counters, stores dispatch context for file-offset translation, prepares a staging buffer with fetched arguments, and sends records to trace buffers and/or perf buffers. Disabling removes trace files or profile flags, unregisters uprobes, synchronizes unregister teardown, and releases staging buffers when the last user goes away.

## Dependencies

The file depends on uprobes, trace dynamic events, trace probe parsing/fetch helpers, tracefs file operations, security lockdown checks, perf events, optional BPF events, per-CPU allocation, RCU list traversal, and user access helpers.

## Integration Points

Tracefs files `uprobe_events` and `uprobe_profile` are created at `fs_initcall`. Dynamic events share naming and argument handling with `trace_probe`. Perf can install mm-specific or system-wide filters. BPF receives uprobe metadata through `bpf_get_uprobe_info()`.

## Risks

Reference-counter offsets must match for identical inode/offset probes. Lifetime is split across dynamic events, trace probe siblings, path references, per-CPU buffers, and uprobe registrations. Filter changes for target mm state are lock-sensitive. In this snapshot, the perf helper area visibly contains a malformed duplicated brace around `trace_uprobe_filter_event()`, which is a direct build-risk signal if present in the source.

## Test/Build Signals

Build configurations should cover plain tracing, `CONFIG_PERF_EVENTS`, and `CONFIG_BPF_EVENTS`. Runtime checks include creating/deleting probe and return-probe commands, verifying `uprobe_profile` hit counts, enabling tracefs and perf users independently, testing mm-specific perf filters, and checking teardown of busy events returns `-EBUSY`.
