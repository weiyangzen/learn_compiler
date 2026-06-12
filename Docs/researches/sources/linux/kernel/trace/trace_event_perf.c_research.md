# Research: sources/linux/kernel/trace/trace_event_perf.c

## Purpose
`trace_event_perf.c` connects ftrace trace events to the perf event subsystem. It handles permission checks, per-event perf registration, local kprobe/uprobe perf events, per-CPU perf event lists, trace sample buffers, and function-trace perf integration.

## Important APIs/Data Structures
- `perf_trace_init()` finds a trace event by event ID and initializes perf tracing for it.
- `perf_trace_destroy()` closes and unregisters the perf trace event.
- `perf_kprobe_init()` / `perf_kprobe_destroy()` and `perf_uprobe_init()` / `perf_uprobe_destroy()` create local probe events for perf.
- `perf_trace_add()` and `perf_trace_del()` add/remove active perf events from per-CPU hlist storage unless the event class handles it.
- `perf_trace_buf_alloc()` allocates a per-CPU recursion-context trace sample buffer.
- `perf_trace_buf_update()` fills generic trace entry metadata.
- `perf_ftrace_event_register()` implements perf registration callbacks for function tracing.

## Control Flow
`perf_trace_init()` locks `event_mutex`, searches `ftrace_events` for the requested trace event type, takes a reference, checks permissions, allocates per-event per-CPU hlist heads and global per-context buffers as needed, calls the trace event class registration callback, and opens the event. Destroy reverses this sequence and releases the event reference. Add/del operations either delegate to class callbacks or update this CPU's hlist under RCU. Kprobe and uprobe perf events create local trace probe event calls first, then use the same perf trace initialization and destroy the local probe when done. Function tracing registers a private `ftrace_ops`, filters activity to the CPU stored in `ops->private`, builds a `TRACE_FN` sample, and submits it to perf.

## Dependencies
The file depends on perf event internals, trace event classes, ftrace event lists, kprobe/uprobe dynamic local event creators, ftrace function callbacks, RCU hlist handling, per-CPU allocation, security helpers, and recursion context management.

## Integration Points
- Called from perf tracepoint event setup paths for `PERF_TYPE_TRACEPOINT`.
- Uses trace event class `reg()` callbacks with `TRACE_REG_PERF_*` states.
- Shares event references with ftrace event lifetime management.
- Probe perf paths integrate with `trace_kprobe` and `trace_uprobe` local event creation APIs.
- `trace_entries.h` points the built-in function trace event at `perf_ftrace_event_register`.

## Risks
- Raw tracepoint data can leak kernel information; permission checks must enforce `perf_allow_tracepoint()` except for safe cases.
- Function trace perf events disallow user callchains and user stack samples to avoid page-fault recursion hazards.
- Global perf trace buffers are allocated only when `total_ref_count` transitions from zero and must be freed exactly on the final unregister.
- `perf_trace_buf_alloc()` must zero aligned trailing bytes to avoid leaking stack data.
- Event class callbacks can override default add/del behavior, so return value semantics are important.

## Test/Build Signals
- Build with `CONFIG_PERF_EVENTS`, `CONFIG_EVENT_TRACING`, `CONFIG_KPROBE_EVENTS`, `CONFIG_UPROBE_EVENTS`, and `CONFIG_FUNCTION_TRACER` for full coverage.
- Runtime tests should open tracepoint perf events, sample raw payloads with permission checks, add/remove events on CPUs, and destroy them cleanly.
- Probe tests should create perf kprobe/uprobe events and verify local trace event cleanup.
- Function trace perf tests should validate CPU filtering and rejection of user callchains/user stack sampling.
