# Research: sources/linux/include/trace/trace_events.h

## Purpose
This header is the central multi-pass macro engine for standard TRACE_EVENT declarations. It is trace infrastructure rather than a subsystem event list, and its job is to transform declarative trace macros into registration data, callbacks, output functions, and optional perf integration.

## Important APIs/Data Structures
Important macros include `TRACE_SYSTEM_VAR`, `TRACE_EVENT(name, proto, args, tstruct, assign, print)`, `TRACE_EVENT_SYSCALL(name, proto, args, tstruct, assign, print, reg, unreg)`, `DECLARE_EVENT_CLASS(name, proto, args, tstruct, assign, print)`, `DECLARE_EVENT_SYSCALL_CLASS`, `DEFINE_EVENT(template, name, proto, args)`, `DEFINE_EVENT_FN(template, name, proto, args, reg, unreg)`, `DEFINE_EVENT_PRINT(template, name, proto, args, print)`, `TRACE_EVENT_FN`, `TRACE_EVENT_FN_COND`, `TRACE_EVENT_FLAGS(name, value)`, `TRACE_EVENT_PERF_PERM(name, expr...)`, `DECLARE_EVENT_CLASS(call, proto, args, tstruct, assign, print)`, `DECLARE_EVENT_SYSCALL_CLASS`, `DEFINE_EVENT(template, name, proto, args)`, `DEFINE_EVENT_PRINT(template, name, proto, args, print)`, `TRACE_EVENT_FLAGS(event, flag)`, `TRACE_EVENT_PERF_PERM(event, expr...)`, `DECLARE_EVENT_CLASS(call, proto, args, tstruct, assign, print)`, `DECLARE_EVENT_SYSCALL_CLASS`, `DEFINE_EVENT_PRINT(template, call, proto, args, print)`, `DECLARE_EVENT_CLASS(call, proto, args, tstruct, func, print)`, plus 16 more. Referenced structures include `trace_event_raw_`, `trace_entry`, `trace_event_class`, `trace_event_call`, `trace_event_data_offsets_`, `trace_iterator`, `trace_seq`, `trace_event`, `trace_event_functions`, `trace_event_fields`, `trace_event_file`, `ring_buffer_event`, `trace_buffer`, `trace_event_buffer`. The file's API is consumed by other headers at preprocessor time, so macros such as `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, `DEFINE_EVENT`, and syscall/custom-event variants are the stable interface.

Substantive local helper macros/constants:
- `TRACE_SYSTEM_VAR` = `TRACE_SYSTEM`
- `TRACE_EVENT(name, proto, args, tstruct, assign, print)` = `\`
- `TRACE_EVENT_SYSCALL(name, proto, args, tstruct, assign, print, reg, unreg)` = `\`
- `DECLARE_EVENT_CLASS(name, proto, args, tstruct, assign, print)` = `\`
- `DECLARE_EVENT_SYSCALL_CLASS` = `DECLARE_EVENT_CLASS`
- `DEFINE_EVENT(template, name, proto, args)` = `\`
- `DEFINE_EVENT_FN(template, name, proto, args, reg, unreg)` = `\`
- `DEFINE_EVENT_PRINT(template, name, proto, args, print)` = `\`
- `TRACE_EVENT_FN` = `(name, proto, args, tstruct, \`
- `TRACE_EVENT_FN_COND` = `(name, proto, args, cond, tstruct, \`
- `TRACE_EVENT_FLAGS(name, value)` = `\`
- `TRACE_EVENT_PERF_PERM(name, expr...)` = `\`
- `DECLARE_EVENT_CLASS(call, proto, args, tstruct, assign, print)` = `\`
- `DECLARE_EVENT_SYSCALL_CLASS` = `DECLARE_EVENT_CLASS`
- `DEFINE_EVENT(template, name, proto, args)` = `(empty replacement)`
- `DEFINE_EVENT_PRINT(template, name, proto, args, print)` = `(empty replacement)`
- `TRACE_EVENT_FLAGS(event, flag)` = `(empty replacement)`
- `TRACE_EVENT_PERF_PERM(event, expr...)` = `(empty replacement)`
- ... 16 additional macro definitions in the same header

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
