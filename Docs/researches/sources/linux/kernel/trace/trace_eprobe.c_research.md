# Research: sources/linux/kernel/trace/trace_eprobe.c

## Purpose
`trace_eprobe.c` implements event probes, a dynamic event type that attaches to an existing trace event and emits a new synthetic-like event whose fields are fetched from the triggering event record.

## Important APIs/Data Structures
- `struct trace_eprobe` stores the attached event system/name, optional filter string, referenced source `trace_event_call`, embedded `struct dyn_event`, and `struct trace_probe`.
- `struct eprobe_data` links an enabled eprobe trigger to the eprobe event file.
- `eprobe_dyn_event_ops` provides create/show/busy/free/match callbacks for `dynamic_events`.
- `__trace_eprobe_create()` parses `e[:[GRP/][ENAME]] SYSTEM.EVENT [FETCHARGS] [if FILTER]`.
- `enable_trace_eprobe()` and `disable_trace_eprobe()` connect or disconnect hidden event triggers from the source event.
- `process_fetch_insn()` and `get_event_field()` fetch source event fields for probe arguments.

## Control Flow
At core init, `trace_events_eprobe_init_early()` registers the eprobe dynamic event backend. Creating an eprobe parses the target event name, optional output group/name, fetch arguments, and optional filter. Under `event_mutex`, it finds and references a non-probe source event, allocates a `trace_eprobe`, parses fetch args in trace-event context, sets print format and event callbacks, registers the new trace event call, and adds it to the dynamic event list. Enabling the eprobe event adds a private trigger to the source event's trigger list. When the source event fires, the trigger receives the original record, reserves an output event buffer, stores fetched arguments, and commits the eprobe event. Disabling removes the trigger and synchronizes tracepoints before freeing private trigger state.

## Dependencies
The file depends on dynamic event infrastructure, trace probe parsing and fetch instruction helpers, trace event trigger infrastructure, event filters, trace event registration, RCU list handling, and `event_mutex`.

## Integration Points
- Exposed through the generic `dynamic_events` file with commands beginning `e`.
- Uses `trace_probe` infrastructure for event naming, argument parsing, format generation, file links, and enable state.
- Attaches to ordinary trace events found in `ftrace_events`, explicitly skipping ignore, kprobe, uprobe, and eprobe events.
- Uses event trigger machinery internally but does not register a user-facing trigger command.

## Risks
- Source event lifetime is protected by `trace_event_try_get_ref()` and released during cleanup; missed puts would leak event references.
- Filters are parsed against the source event, not the generated eprobe event, which callers must understand.
- Trigger rollback on partial enable failures must disable already-added triggers and restore trace_probe file/profile flags.
- `get_event_field()` must correctly handle dynamic, relative dynamic, static, and pointer string fields; mistakes can read the wrong record bytes.
- The file contains a duplicate declaration of `struct trace_event *probed_event;` in `print_eprobe_event()` in this source snapshot, which would be a compile-time issue if not already patched elsewhere.

## Test/Build Signals
- Build with `CONFIG_EPROBE_EVENTS` and event tracing enabled.
- Runtime tests should create an eprobe through `dynamic_events`, list it, enable it, trigger the source event, verify fetched fields and filter behavior, then delete it.
- Negative tests should cover missing source events, too many arguments, duplicate output events, invalid filters, busy deletion, and full-command matching.
