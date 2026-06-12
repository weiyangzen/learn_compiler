# Research: sources/linux/kernel/trace/trace_export.c

## Purpose

`trace_export.c` converts internal ftrace entry definitions from `trace_entries.h` into compile-time checked structures, field arrays, trace event classes, and exported `trace_event_call` objects. Its role is mostly macro expansion: make core ftrace record types visible through the trace-event infrastructure while marking them as ignore-enable events.

## Important APIs/Data Structures

- `ftrace_event_register()`: stub registration callback used for events with triggers in this generated event-class context.
- Macro layers around `FTRACE_ENTRY`, `FTRACE_ENTRY_DUP`, and `FTRACE_ENTRY_REG` generate:
  - `struct ____ftrace_<name>` compile-check structures.
  - `ftrace_event_fields_<name>[]` arrays of `struct trace_event_fields`.
  - `event_class_ftrace_<call>` trace event classes.
  - `event_<call>` `struct trace_event_call` instances.
  - `__event_<call>` pointers placed in the `_ftrace_events` section.
- Field macros map `__field`, `__field_fn`, packed fields, arrays, stack arrays, descriptor fields, and dynamic arrays into either C struct members or trace-event field descriptors.
- `ftrace_event_is_function()` identifies the generated function event call by comparing against `event_function`.

## Control Flow

The file includes `trace_entries.h` three times under different macro definitions. The first pass builds temporary C structures and forces `printk(print)` compilation checks for each ftrace print format. The second pass builds `struct trace_event_fields` arrays describing the fields and filter types. The final pass builds event classes and `trace_event_call` objects, then emits them into `_ftrace_events`.

There is no runtime state machine in this file. Runtime consumers use the generated symbols and section entries registered by the broader tracing initialization path.

## Dependencies

This file depends on `trace_entries.h` for the list of internal ftrace entries and on `trace_output.h` for trace-event field and filter metadata. It includes kallsyms, seq_file, uaccess, ftrace, module, and init headers because generated entries and print format checks may rely on tracing types and symbols.

## Integration Points

- Generated `trace_event_call` objects integrate with the trace-event registry through the `_ftrace_events` linker section.
- `TRACE_EVENT_FL_IGNORE_ENABLE` marks these calls as not directly user-enabled like normal tracepoints.
- `FILTER_TRACE_FN` from `__field_fn` supports function-address-aware filtering.
- `ftrace_event_is_function()` is a small helper used by other tracing code to special-case the function trace event.

## Risks

- Macro changes can silently affect every ftrace entry generated from `trace_entries.h`.
- Field size, alignment, signedness, and filter-type metadata must match the actual ring-buffer record layout.
- Print-format checking intentionally relies on compile-time expansion; changing `F_printk` or `__entry` handling can break format validation or string generation.
- Dynamic arrays are represented with size zero in field descriptors; consumers must understand this convention.

## Test/Build Signals

- The main signal is successful kernel compilation: malformed `trace_entries.h` field or print definitions should fail during macro expansion.
- Runtime tracefs format files for ftrace events should show field metadata consistent with generated record structures.
- Filtering on function fields should exercise `FILTER_TRACE_FN`.
- `ftrace_event_is_function(&event_function)` should return true and false for unrelated generated events.
