# Research: sources/linux/include/trace/perf.h

## Purpose
This header adapts trace-event class and event declarations into perf callback plumbing and per-event perf accounting hooks. It is trace infrastructure rather than a subsystem event list, and its job is to transform declarative trace macros into registration data, callbacks, output functions, and optional perf integration.

## Important APIs/Data Structures
Important macros include `__perf_count(c)`, `__perf_task(t)`, `__DECLARE_EVENT_CLASS(call, proto, args, tstruct, assign, print)`, `DECLARE_EVENT_CLASS(call, proto, args, tstruct, assign, print)`, `DECLARE_EVENT_SYSCALL_CLASS(call, proto, args, tstruct, assign, print)`, `DEFINE_EVENT(template, call, proto, args)`, `DEFINE_EVENT_PRINT(template, name, proto, args, print)`. Referenced structures include `trace_event_call`, `trace_event_data_offsets_`, `trace_event_raw_`, `pt_regs`, `task_struct`, `hlist_head`. The file's API is consumed by other headers at preprocessor time, so macros such as `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, `DEFINE_EVENT`, and syscall/custom-event variants are the stable interface.

Substantive local helper macros/constants:
- `__perf_count(c)` = `(__count = (c))`
- `__perf_task(t)` = `(__task = (t))`
- `__DECLARE_EVENT_CLASS(call, proto, args, tstruct, assign, print)` = `\`
- `DECLARE_EVENT_CLASS(call, proto, args, tstruct, assign, print)` = `\`
- `DECLARE_EVENT_SYSCALL_CLASS(call, proto, args, tstruct, assign, print)` = `\`
- `DEFINE_EVENT(template, call, proto, args)` = `\`
- `DEFINE_EVENT_PRINT(template, name, proto, args, print)` = `\`

## Control Flow
Control is dominated by staged inclusion. Event declarations are first parsed as structure definitions, then as offset calculators, print functions, field descriptions, assignment callbacks, and event-class declarations. Runtime control enters only after generated trace calls are invoked and the tracing core checks enablement, reserves buffer space, fills entries, and dispatches output/perf callbacks.

## Dependencies
Direct includes are `"stages/stage6_event_callback.h"`, `TRACE_INCLUDE(TRACE_INCLUDE_FILE)`. The file depends on Linux trace core types, the stage headers in `include/trace/stages`, compiler attributes for generated sections, and architecture syscall or perf context types where applicable.

## Integration Points
Every standard or custom tracepoint provider ultimately relies on this infrastructure. Consumers include ftrace/tracefs, perf, eBPF tracepoint attachment, syscall tracing, and kernel subsystems that expose diagnostic events through trace macros.

## Risks
This is high-blast-radius macro infrastructure. Include-order mistakes, missing `#undef` cleanup, field-offset miscalculation, callback signature drift, or perf/syscall metadata mismatch can break many unrelated trace providers. Generated names are token-pasted, so translators must preserve the exact macro expansion model.

## Test/Build Signals
Build signals include compiling trace providers across multiple subsystems and ensuring generated symbols do not collide. Runtime signals include visible tracefs events, valid event `format` files, perf tracepoint enumeration, and successful BPF attachment to generated tracepoints.
