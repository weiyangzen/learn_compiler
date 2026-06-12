# Research: sources/linux/kernel/trace/trace_events_hist.c

## Purpose
`trace_events_hist.c` implements trace event histogram triggers for ftrace/tracefs. It parses `hist:` trigger commands, builds key/value/variable expressions, stores per-key aggregates in `struct tracing_map`, prints histogram output, supports named triggers and pause/continue/clear operations, and runs actions such as `onmatch()`, `onmax()`, `onchange()`, `save()`, `snapshot()`, and synthetic-event tracing.

## Important APIs and Data Structures
- `struct hist_trigger_attrs` holds the parsed command attributes: keys, values, sort keys, trigger name, clock, pause/continue/clear flags, map size, variable assignments, and action strings.
- `struct hist_trigger_data` is the live trigger object. It owns `fields[]`, key/value counts, `struct tracing_map *map`, sort keys, event file, variable references, action objects, field variables, and auto-created helper histograms.
- `struct hist_field` represents a key, value, expression, constant, variable, variable reference, string, stacktrace, CPU, timestamp, or synthetic helper. Its `fn_num` selects the runtime read/evaluate function dispatched by `hist_fn_call()`.
- `struct hist_var`, `struct field_var`, `struct field_var_hist`, `struct action_data`, `struct track_data`, and `struct hist_elt_data` carry variable indexes, field-to-variable adapters, action state, tracked max/change state, and per-map-entry private data.
- Public tracefs surfaces are `event_hist_fops` for event histogram display/poll and optional `event_hist_debug_fops` under `CONFIG_HIST_TRIGGERS_DEBUG`.
- Registered event commands are `trigger_hist_cmd`, `trigger_hist_enable_cmd`, and `trigger_hist_disable_cmd`.

## Control Flow
Command handling enters through `event_hist_trigger_parse()`. It separates the histogram command from an optional `if` filter, normalizes `.sym-offset` for expression parsing, calls `parse_hist_trigger_attrs()`, creates `hist_trigger_data` through `create_hist_data()`, attaches a trigger filter, and then either unregisters, updates an existing trigger, or registers and enables a new trigger.

Creation is staged. `parse_actions()` turns action strings into `action_data`; `create_hist_fields()` parses variable definitions, creates the implicit `hitcount` value, explicit values, variable fields, and key fields; `create_sort_keys()` validates sort fields. Once the `tracing_map` exists, `create_tracing_map_fields()` registers key, sum, and variable slots. `create_actions()` resolves synthetic event fields, variable references, onmax/onchange tracking variables, save variables, and snapshot state.

Runtime execution is `event_hist_trigger()`. It gets a per-CPU `hist_pad`, evaluates each key field into either a single key or a compound key, resolves pre-insert variable references when needed, inserts or finds a `tracing_map_elt`, updates sums and variables via `hist_trigger_elt_update()`, resolves post-update variable references, runs configured actions, wakes histogram poll waiters, and releases the pad.

Output paths sort and print map contents. `hist_show()` walks event triggers and calls `hist_trigger_show()`, which sorts map entries, computes optional percentage/graph stats, prints keys and values, action state, snapshot information, and map totals. `event_hist_trigger_print()` reconstructs the active trigger specification for normal trigger display.

## Dependencies
The file depends on Linux tracing infrastructure and local trace helpers: `trace_events.h`, `tracefs`, event trigger registration, `trace_event_file`, `ftrace_event_field`, filter parsing, trace clocks, named triggers, synthetic events from `trace_synth.h`, stacktrace capture, `tracing_map.h`, trace buffers, RCU trigger lists, and optional snapshot support. It also relies on field helpers such as `trace_find_event_field()`, `is_string_field()`, dynamic string encodings, syscall name lookup, and gfp flag printing support through included trace event headers.

## Integration Points
- Adds the `hist` event trigger command through `register_trigger_hist_cmd()`.
- Adds `enable_hist` and `disable_hist` trigger commands through `register_trigger_hist_enable_disable_cmds()`.
- Integrates with per-event tracefs files through `event_hist_fops`, exposing sorted histogram contents and poll notifications on hit-count changes.
- Uses `tracing_map` as the aggregation backend, including map-private allocation callbacks for command strings, saved comm strings, variable reference arrays, and string variable storage.
- Interacts with synthetic events by locating `struct synth_event`, validating parameter type/count compatibility, incrementing/decrementing synthetic event refs, and emitting events through `trace_synth()`.
- Can create helper hist triggers on related events when an action parameter names a field that must be converted into a variable on another compatible histogram.
- Adjusts trace clocks and filter-buffering behavior when timestamp fields are used.

## Risks
- Parser complexity is high: key/value expressions, variable references, field modifiers, actions, filters, and named trigger matching all share mutable command strings. Small parsing changes can break tracefs ABI compatibility.
- Variable reference lifetime is subtle. Cross-event references, named triggers, helper histograms, and `save_hist_vars()`/`remove_hist_vars()` must stay balanced or actions can observe stale data.
- Runtime execution can happen in normal, softirq, IRQ, and NMI contexts. The per-CPU `hist_pad` depth and no-allocation fast path are important for correctness under nested tracepoints.
- String, dynamic string, relative dynamic string, stacktrace, and execname fields all use different storage and copy rules. Size or offset mistakes can corrupt histogram keys or saved variables.
- Timestamp triggers change trace clock and disable per-CPU filter buffering through refcount-like state; mismatched register/unregister paths can leave tracing behavior altered.
- Synthetic action validation must match field type, signedness, size, string dynamic/static behavior, and parameter count. Weak validation could emit malformed synthetic events.

## Test/Build Signals
- Build coverage should include `CONFIG_HIST_TRIGGERS`, `CONFIG_TRACER_SNAPSHOT`, `CONFIG_HIST_TRIGGERS_DEBUG`, stacktrace support, and synthetic events.
- Useful runtime signals include creating/removing `hist:` triggers with numeric, string, timestamp, CPU, comm, stacktrace, log2, bucket, percent, and graph fields.
- Exercise variable definitions and references, including local `$var`, qualified `system.event.$var`, expressions, constants, division by constants and zero rejection, and timestamp unit mismatch rejection.
- Validate actions with `onmatch().trace()`, `onmax().save()`, `onchange().snapshot()`, direct field-to-variable creation, and synthetic event refcount cleanup on removal.
- Check tracefs output through the event `hist` file, poll behavior, trigger printing, pause/continue/clear, named trigger matching, and unregistration while referenced variables exist.
