# Research: sources/linux/include/trace/trace_custom_events.h

## Purpose
This header builds custom trace event classes and definitions outside the standard TRACE_EVENT provider path. It is trace infrastructure rather than a subsystem event list, and its job is to transform declarative trace macros into registration data, callbacks, output functions, and optional perf integration.

## Important APIs/Data Structures
Important macros include `TRACE_SYSTEM`, `TRACE_SYSTEM_VAR`, `TRACE_CUSTOM_EVENT(name, proto, args, tstruct, assign, print)`, `DECLARE_CUSTOM_EVENT_CLASS(name, proto, args, tstruct, assign, print)`, `DEFINE_CUSTOM_EVENT(template, name, proto, args)`, `DECLARE_CUSTOM_EVENT_CLASS(call, proto, args, tstruct, assign, print)`, `DEFINE_CUSTOM_EVENT(template, name, proto, args)`, `DECLARE_CUSTOM_EVENT_CLASS(call, proto, args, tstruct, assign, print)`, `DECLARE_CUSTOM_EVENT_CLASS(call, proto, args, tstruct, func, print)`, `DECLARE_CUSTOM_EVENT_CLASS(call, proto, args, tstruct, assign, print)`, `DECLARE_CUSTOM_EVENT_CLASS(call, proto, args, tstruct, assign, print)`, `DEFINE_CUSTOM_EVENT(template, call, proto, args)`, `DECLARE_CUSTOM_EVENT_CLASS(call, proto, args, tstruct, assign, print)`, `DEFINE_CUSTOM_EVENT(template, call, proto, args)`. Referenced structures include `trace_custom_event_raw_`, `trace_entry`, `trace_event_class`, `trace_event_call`, `trace_custom_event_data_offsets_`, `trace_iterator`, `trace_event`, `trace_seq`, `trace_event_functions`, `trace_event_fields`, `trace_event_file`, `trace_event_buffer`, `tracepoint`. The file's API is consumed by other headers at preprocessor time, so macros such as `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, `DEFINE_EVENT`, and syscall/custom-event variants are the stable interface.

Substantive local helper macros/constants:
- `TRACE_SYSTEM_VAR` = `TRACE_SYSTEM`
- `TRACE_CUSTOM_EVENT(name, proto, args, tstruct, assign, print)` = `\`
- `DECLARE_CUSTOM_EVENT_CLASS(name, proto, args, tstruct, assign, print)` = `\`
- `DEFINE_CUSTOM_EVENT(template, name, proto, args)` = `\`
- `DECLARE_CUSTOM_EVENT_CLASS(call, proto, args, tstruct, assign, print)` = `\`
- `DEFINE_CUSTOM_EVENT(template, name, proto, args)` = `(empty replacement)`
- `DECLARE_CUSTOM_EVENT_CLASS(call, proto, args, tstruct, assign, print)` = `\`
- `DECLARE_CUSTOM_EVENT_CLASS(call, proto, args, tstruct, func, print)` = `\`
- `DECLARE_CUSTOM_EVENT_CLASS(call, proto, args, tstruct, assign, print)` = `\`
- `DECLARE_CUSTOM_EVENT_CLASS(call, proto, args, tstruct, assign, print)` = `\`
- `DEFINE_CUSTOM_EVENT(template, call, proto, args)` = `\`
- `DECLARE_CUSTOM_EVENT_CLASS(call, proto, args, tstruct, assign, print)` = `\`
- `DEFINE_CUSTOM_EVENT(template, call, proto, args)` = `\`

## Control Flow
Control is dominated by staged inclusion. Event declarations are first parsed as structure definitions, then as offset calculators, print functions, field descriptions, assignment callbacks, and event-class declarations. Runtime control enters only after generated trace calls are invoked and the tracing core checks enablement, reserves buffer space, fills entries, and dispatches output/perf callbacks.

## Dependencies
Direct includes are `<linux/trace_events.h>`, `"stages/init.h"`, `"stages/stage1_struct_define.h"`, `TRACE_INCLUDE(TRACE_INCLUDE_FILE)`, `"stages/stage2_data_offsets.h"`, `TRACE_INCLUDE(TRACE_INCLUDE_FILE)`, `"stages/stage3_trace_output.h"`, `TRACE_INCLUDE(TRACE_INCLUDE_FILE)`, `"stages/stage4_event_fields.h"`, `TRACE_INCLUDE(TRACE_INCLUDE_FILE)`, `"stages/stage5_get_offsets.h"`, `TRACE_INCLUDE(TRACE_INCLUDE_FILE)`, plus 4 more. The file depends on Linux trace core types, the stage headers in `include/trace/stages`, compiler attributes for generated sections, and architecture syscall or perf context types where applicable.

## Integration Points
Every standard or custom tracepoint provider ultimately relies on this infrastructure. Consumers include ftrace/tracefs, perf, eBPF tracepoint attachment, syscall tracing, and kernel subsystems that expose diagnostic events through trace macros.

## Risks
This is high-blast-radius macro infrastructure. Include-order mistakes, missing `#undef` cleanup, field-offset miscalculation, callback signature drift, or perf/syscall metadata mismatch can break many unrelated trace providers. Generated names are token-pasted, so translators must preserve the exact macro expansion model.

## Test/Build Signals
Build signals include compiling trace providers across multiple subsystems and ensuring generated symbols do not collide. Runtime signals include visible tracefs events, valid event `format` files, perf tracepoint enumeration, and successful BPF attachment to generated tracepoints.
