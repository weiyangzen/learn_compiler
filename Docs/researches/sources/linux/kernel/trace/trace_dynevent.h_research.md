# Research: sources/linux/kernel/trace/trace_dynevent.h

## Purpose
`trace_dynevent.h` defines the common dynamic event interface shared by dynamic trace event providers and the generic `dynamic_events` control implementation.

## Important APIs/Data Structures
- `struct dyn_event_operations` defines required backend callbacks: `create`, `show`, `is_busy`, `free`, and `match`.
- `struct dyn_event` is the embedded list node and operations pointer every dynamic event instance carries.
- `dyn_event_init()`, `dyn_event_add()`, and `dyn_event_remove()` initialize and link dynamic events.
- `for_each_dyn_event` and `for_each_dyn_event_safe` iterate the global dynamic event list.
- `struct dynevent_arg` and `struct dynevent_arg_pair` represent generated command fragments.
- Function prototypes expose dynamic event registration, create/release, seq iteration, and command-builder helpers.

## Control Flow
Providers initialize an embedded `struct dyn_event` with their operations table, register that table with `dyn_event_register()`, and add instances with `dyn_event_add()` after their trace event call has been registered. The generic control file later calls provider callbacks for create, list, match, busy checks, and release. Generated command users initialize a `struct dynevent_cmd`, append arguments or strings, and call `dynevent_create()` to run the backend-specific command function.

## Dependencies
The header depends on kernel list, mutex, seq file, and tracing internals from `trace.h`. It also uses `struct dynevent_cmd`, `enum dynevent_type`, and `dynevent_create_fn_t` definitions supplied through included tracing headers.

## Integration Points
- Included by `trace_dynevent.c` and dynamic event providers such as eprobe, kprobe, uprobe, and synthetic event code.
- `dyn_event_add()` marks the associated `struct trace_event_call` with `TRACE_EVENT_FL_DYNAMIC`.
- Iteration macros assume `dyn_event_list` is protected by `event_mutex`.

## Risks
- Backends must provide all operations; `dyn_event_register()` rejects incomplete tables.
- `dyn_event_add()` and `dyn_event_remove()` require `event_mutex`, enforced only by lockdep assertions.
- The command-builder API stores raw string pointers in argument structs, so callers must preserve string lifetime until append completes.

## Test/Build Signals
- Compile dynamic event providers against this header with lockdep enabled to catch missing `event_mutex` holds.
- Runtime tests should verify each backend can show and delete events through the generic `dynamic_events` file.
- Static checks should confirm all providers handle `match()` and `is_busy()` consistently.
