# Research: sources/linux/kernel/trace/trace_synth.h

## Purpose
`trace_synth.h` declares core structures for synthetic trace events. Synthetic events are dynamic events that combine fields into a generated trace event under the `synthetic` system.

## Important APIs/Data Structures
- `SYNTH_SYSTEM` names the synthetic event system.
- `SYNTH_FIELDS_MAX` limits the number of fields.
- `STR_VAR_LEN_MAX` ties synthetic string variable storage to `MAX_FILTER_STR_VAL`.
- `struct synth_field` describes each field's type, name, size, offset, position, signedness, string/dynamic status, and stack behavior.
- `struct synth_event` embeds a `dyn_event`, reference count, name, field arrays, u64 count, trace event class/call, tracepoint pointer, and owning module pointer.
- `find_synth_event()` looks up a synthetic event by name.

## Control Flow
This header only defines the contract. Implementations allocate `synth_event` objects, populate field descriptors, register a trace event class/call and tracepoint, maintain dynamic field lists, and expose lookup through `find_synth_event()`.

## Dependencies
The header includes `trace_dynevent.h` and relies on tracing core types such as `struct trace_event_class`, `struct trace_event_call`, `struct tracepoint`, and `struct module` being available through included tracing headers.

## Integration Points
Synthetic event implementation files and histogram trigger code include this header to create, find, reference, and emit synthetic events. The structures connect dynamic event management to trace event registration and tracepoint emission.

## Risks
- Field offsets, `n_u64`, and dynamic field metadata must match the generated event layout; inconsistencies can corrupt emitted records.
- Reference and module ownership are represented in the struct but enforced by implementation code elsewhere.
- `STR_VAR_LEN_MAX` must remain compatible with filter string limits and u64 alignment assumptions.

## Test/Build Signals
Build coverage comes from synthetic event implementation files. Runtime signals include successful creation and lookup of synthetic events, correct format files under the `synthetic` event system, and histogram triggers emitting expected fields.
