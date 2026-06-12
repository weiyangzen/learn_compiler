# Research: sources/linux/kernel/trace/trace_events_synth.c

## Purpose
`trace_events_synth.c` implements synthetic trace events. It lets users and kernel code define dynamic events under the `synthetic` system, register them with the trace event core, print and delete them through tracefs/dyn-event interfaces, and emit instances from hist triggers or exported kernel APIs.

## Important APIs and Data Structures
- `struct synth_event` is the owning dynamic event object. It embeds a `dyn_event`, `trace_event_call`, `trace_event_class`, generated tracepoint, fields, dynamic field list, field counts, `n_u64` storage width, module owner, and reference count.
- `struct synth_field` describes one field: type, name, size, offset in `union trace_synth_field` storage, signedness, string/stack flags, dynamic flag, and original field position.
- `struct synth_trace_event` is the raw ring-buffer layout: a `trace_entry` followed by flexible `union trace_synth_field fields[]`; dynamic strings and stacks are appended after the fixed field array.
- `synth_event_ops` integrates synthetic events with the generic `dyn_event` framework.
- Exported creation APIs include `synth_event_cmd_init()`, `synth_event_add_field()`, `synth_event_add_field_str()`, `synth_event_add_fields()`, `__synth_event_gen_cmd_start()`, `synth_event_gen_cmd_array_start()`, `synth_event_create()`, and `synth_event_delete()`.
- Exported tracing APIs include `synth_event_trace()`, `synth_event_trace_array()`, `synth_event_trace_start()`, `synth_event_add_next_val()`, `synth_event_add_val()`, and `synth_event_trace_end()`.

## Control Flow
Event definition starts through either tracefs writes to `synthetic_events`, dyn-event commands, or exported command-building APIs. `create_or_delete_synth_event()` parses classic commands; `create_synth_event()` handles the `s:` dyn-event form; both route creation to `__create_synth_event()`. That function validates the event name, rejects duplicates under `event_mutex`, splits field specifications, parses each field with `parse_synth_field()`, allocates `struct synth_event`, registers it with the trace event core, and adds it to the dyn-event list.

Registration in `register_synth_event()` creates a synthetic tracepoint, initializes the event class, registers a trace event id, installs `trace_event_raw_event_synth()` as the probe, adds the event call, and generates `print_fmt`. Field definition later runs through `synth_event_define_fields()`, which exposes each synthetic field to filtering/format output and computes `n_u64` offsets, including fixed string slots.

Emission has two main paths. Histogram actions call `trace_event_raw_event_synth()` through the event class probe with `var_ref_vals` and field-index mapping; it computes dynamic payload size, reserves a nested ring-buffer event, copies string/stack/numeric values, and commits. Exported APIs use `__synth_event_trace_init()`, `__synth_event_trace_start()`, value copy helpers, and `__synth_event_trace_end()` to emit from varargs, arrays, or piecewise field setting.

Deletion uses `synth_event_delete()` or dyn-event release. `destroy_synth_event()` and `synth_event_release()` reject deletion while hist triggers or dynamic tracing users hold refs, unregister the trace event call, remove the dyn-event, and free fields, print format, tracepoint, and names.

## Dependencies
The file depends on trace event core registration, dynamic event infrastructure, tracefs, event mutex locking, trace probes/dynevent command builders, trace buffers, ring-buffer nesting helpers, field definition helpers, gfp flag print names, security lockdown checks, module refcounting, and synthetic event declarations in `trace_synth.h`. It also uses fetch helpers for fault-tolerant string copying and dynamic string layout.

## Integration Points
- Registers `synth_event_ops` at `core_initcall()` so synthetic events can be used before tracefs is fully available.
- Creates the top-level `synthetic_events` tracefs file at init for listing, creation, deletion, and truncate-all behavior.
- Exposes synthetic events as regular trace event calls under the `synthetic` system, with generated `format`, `print_fmt`, filters, enable state, and trace buffer records.
- Provides `find_synth_event()` and reference counting used by histogram triggers to validate and emit synthetic events safely.
- Supports module-created synthetic events by pinning the module during trace registration and resetting trace buffers after module event deletion to avoid stale event id interpretation.
- Implements dyn-event show/match/free callbacks so `dynamic_events` can create, display, and remove synthetic events using `s:synthetic/name ...` syntax.

## Risks
- Command parsing preserves backward compatibility with old no-semicolon field syntax. Future field features must maintain the versioning rules in `check_field_version()` and `__create_synth_event()`.
- Dynamic strings and stack fields use `__data_loc`-style offsets into appended payload. Incorrect size accounting in reservation or copy paths can corrupt ring-buffer records.
- Piecewise tracing does not support dynamic fields and forbids mixing ordered and named value addition; callers must always end a started trace to commit and unwind ring-buffer nesting.
- Reference counting spans dyn events, hist trigger actions, trace event registration, perf registration, and module ownership. Imbalance can block deletion or allow stale records.
- String copying uses nofault helpers and substitutes `FAULT_STRING` on failure; user/kernel address-space behavior depends on architecture configuration.
- `synth_event_trace()` and array helpers treat disabled events as non-errors, which is intentional but may hide missing enablement in tests unless trace output is checked.

## Test/Build Signals
- Build coverage should include synthetic events, dyn events, tracefs, module support, perf registration paths, and histogram triggers that emit synthetic events.
- Validate tracefs commands for create, delete, invalid names, duplicate events, too many fields, incomplete `unsigned` types, invalid types, fixed strings, dynamic `char[]`, fixed `char[n]`, stack `long[]`, and `gfp_t` printing.
- Exercise exported APIs by creating events with command builders and field arrays, tracing via varargs and arrays, and using piecewise tracing for non-dynamic fields.
- Runtime checks should confirm `synthetic_events` listing, generated event `format` and `print_fmt`, enable/disable behavior, printed numeric/string/stack/gfp values, and deletion refusal while referenced or busy.
- Hist-trigger integration tests should create a synthetic event, attach `onmatch().trace()` or `trace(<event>,...)`, verify emitted records, then remove hist triggers and confirm refs are released.
