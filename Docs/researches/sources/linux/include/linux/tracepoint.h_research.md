# Research: sources/linux/include/linux/tracepoint.h

## Purpose
This header provides the public macro and helper layer for declaring, defining, registering, and invoking kernel tracepoints.

## Important APIs/data structures
- Registration APIs include `tracepoint_probe_register()`, `tracepoint_probe_unregister()`, notifier registration helpers, and module taint checking.
- Declaration macros include `DECLARE_TRACE()`, `DECLARE_TRACE_CONDITION()`, `DECLARE_EVENT_CLASS()`, `DEFINE_TRACE()`, `DEFINE_TRACE_FN()`, and syscall/Rust variants.
- Fast-path macros generate `trace_<name>()`, `trace_<name>_enabled()`, registration wrappers, and static-call aware dispatch.
- `struct trace_eval_map` and `struct tp_module` support enum/sizeof mapping and module tracepoint iteration.

## Control flow
Tracepoint users declare a prototype and argument list, generated code checks the tracepoint static key and optional condition, enters RCU/SRCU protection where needed, calls each registered probe or static-call trampoline, and exits the protection region. Registration updates probe arrays and synchronizes with RCU tasks trace/SRCU before freeing old state.

## Dependencies
The header includes SMP, SRCU, errno, types, RCU, tracepoint definitions, and static-call support. It has special paths for module tracepoints, syscall tracepoints, and RCU watching validation.

## Integration points
It is the base for `TRACE_EVENT()`-generated instrumentation, subsystem trace hooks, module tracepoints, perf/BPF attachment, and Rust tracepoint definitions.

## Risks
Tracepoint prototypes must exactly match registered probe callbacks. Misusing conditions or RCU annotations can cause probes to run in unsafe contexts. Registration and module unload paths require synchronization to prevent use-after-free.

## Test/build signals
Signals include compiling generated tracepoints, attaching/detaching probes, module load/unload with tracepoints, syscall tracepoint registration, BPF/perf consumers, and disabled-tracepoint fast-path checks.
