# Research: sources/linux/kernel/trace/trace_dynevent.c

## Purpose
`trace_dynevent.c` implements the generic dynamic event control layer behind tracefs `dynamic_events`. It registers event-type backends, parses create/delete commands, lists active dynamic events, releases events, and provides command-building helpers for generated dynamic event commands.

## Important APIs/Data Structures
- `dyn_event_register()` registers a `struct dyn_event_operations` backend.
- `dyn_event_create()` and `dyn_event_release()` create or remove events for a specific backend.
- `dyn_events_release_all()` removes all dynamic events or all events of a given type.
- `dyn_event_seq_start/next/stop()` and `dyn_event_seq_show()` back sequential reads of `dynamic_events`.
- `trace_event_dyn_try_get_ref()`, `trace_event_dyn_put_ref()`, and `trace_event_dyn_busy()` manage dynamic trace event references.
- Command builders include `dynevent_cmd_init()`, `dynevent_arg_add()`, `dynevent_arg_pair_add()`, `dynevent_str_add()`, and `dynevent_create()`.

## Control Flow
Dynamic event backends register their operation tables in `dyn_event_ops_list`. Opening `dynamic_events` checks lockdown and trace instance access; truncating the file releases all events. Writes are parsed by `trace_parse_run_command()`, which calls `create_dyn_event()`. Commands beginning with `-` or `!` are treated as release requests. Other commands are offered to registered backends until one succeeds or returns an error other than `-ECANCELED`. Active events live on `dyn_event_list` under `event_mutex`; reads call each event's backend `show()` method. Generated command helpers append validated fragments into a `seq_buf` and finally call the type-specific runner stored in `struct dynevent_cmd`.

## Dependencies
The file depends on tracefs/debugfs file operations, trace event global lists and `trace_event_sem`, `event_mutex`, argv splitting cleanup helpers, security lockdown, trace command parsing, seq files, and ring-buffer reset helpers.

## Integration Points
- Kprobes, uprobes, eprobes, and synthetic events register backends through this interface.
- Boot-time tracing uses generated dynamic event command helpers for kprobe and synthetic events.
- Tracefs exposes the user-visible `dynamic_events` file during `fs_initcall`.
- Dynamic trace event lifetime is tied into perf/ftrace references through the dynamic refcount helpers.

## Risks
- Backend callbacks are invoked under specific locks; violating those conventions can deadlock or race event removal.
- Event release parses several forms (`-:event`, `system/event`, attached event arguments), so backend `match()` implementations must be precise.
- `dyn_events_release_all()` stops at non-`EBUSY` errors, leaving later events still registered.
- Command-builder buffers return `-E2BIG` on overflow, so callers must size buffers for worst-case generated commands.

## Test/Build Signals
- Build with multiple dynamic event providers to validate registration and command dispatch.
- Runtime tests should create, list, delete one event, truncate `dynamic_events`, and verify busy events return `-EBUSY`.
- Lockdown mode should reject opening the write interface with `LOCKDOWN_TRACEFS`.
