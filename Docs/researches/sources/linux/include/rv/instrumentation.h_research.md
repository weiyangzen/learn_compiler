# Research: sources/linux/include/rv/instrumentation.h

## Purpose
`instrumentation.h` defines small helper macros for attaching and detaching runtime verification monitor handlers to kernel tracepoints.

## Important APIs/Data Structures
The two public macros are `rv_attach_trace_probe(monitor, tp, rv_handler)` and `rv_detach_trace_probe(monitor, tp, rv_handler)`. The attach macro calls `check_trace_callback_type_<tp>()` for compile-time callback signature checking and registers the trace callback. The detach macro unregisters it.

## Control Flow
Monitor initialization calls `rv_attach_trace_probe()` for each tracepoint it observes. Registration failures trigger a `WARN_ONCE()` message that names the monitor and tracepoint. Monitor teardown calls `rv_detach_trace_probe()` to unregister handlers.

## Dependencies
The header depends on `linux/ftrace.h` and generated tracepoint registration functions/macros. It assumes the tracepoint name supplied as `tp` has matching `check_trace_callback_type_`, `register_trace_`, and `unregister_trace_` symbols.

## Integration Points
`ltl_monitor.h` and generated RV monitor code use these macros to connect model event handlers to trace events. They provide the narrow instrumentation bridge between tracepoints and monitor state machines.

## Risks
The macros do not propagate registration failure; they only warn. A monitor can appear enabled while a probe failed to attach unless callers or tests watch warnings. Callback type mismatches are caught at build time, but wrong tracepoint selection can still produce semantically incorrect monitoring.

## Test/Build Signals
Build signals include callback type checking against tracepoint prototypes. Runtime signals include absence of attach warnings, trace callbacks firing when expected, and detach removing callbacks during monitor shutdown.
