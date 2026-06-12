# Research: sources/linux/kernel/trace/ftrace_internal.h

## Purpose

`ftrace_internal.h` is a private coordination header for the kernel tracing implementation. It exposes the internal ftrace registration, startup, shutdown, filter-test, and graph-PID-update hooks needed by tracing translation units without making these helpers part of the broad public ftrace API.

The header also provides compatibility shims for builds without dynamic ftrace, letting callers use the same helper names while falling back to direct register/unregister behavior.

## Important APIs/Data Structures

- `__register_ftrace_function(struct ftrace_ops *ops)` and `__unregister_ftrace_function(struct ftrace_ops *ops)`: low-level list registration functions implemented in `ftrace.c`.
- `extern struct mutex ftrace_lock`: global serialization lock for ftrace state.
- `extern struct ftrace_ops global_ops`: shared global tracing operations object.
- `ftrace_startup()`, `ftrace_shutdown()`: dynamic-ftrace helpers that register/unregister ops and update dynamic call sites.
- `ftrace_ops_test()`: dynamic-ftrace filter predicate for deciding whether an ops applies to an instruction pointer.
- `ftrace_startup_subops()` and `ftrace_shutdown_subops()`: dynamic-ftrace manager/subops helpers.
- `ftrace_graph_active`: graph tracer activity indicator when graph tracing is enabled.
- `fgraph_update_pid_func()`: graph tracer hook used when PID filter state changes under dynamic ftrace.

For non-dynamic ftrace, `ftrace_startup` and `ftrace_shutdown` are macros that call the low-level register/unregister functions and set or clear `FTRACE_OPS_FL_ENABLED`. `ftrace_ops_test()` always returns true in that mode, because static tracing does not maintain dynamic per-address filter records.

## Control Flow

Callers include this header when they need to transition ftrace ops between inactive and active states. Under `CONFIG_DYNAMIC_FTRACE`, startup and shutdown are real functions that can update text patching state, record counts, and hashes. Under non-dynamic ftrace, the macro wrappers only manipulate registration and enabled flags.

Graph tracer integration is similarly conditional. If function graph tracing is built and dynamic ftrace is available, callers can invoke `fgraph_update_pid_func()` when PID filters change. Otherwise the header provides an empty inline so callers do not need local preprocessor branching.

## Dependencies

The header assumes `struct ftrace_ops`, ftrace flags, and `struct mutex` are already known through the includer or included kernel headers. It is protected by `CONFIG_FUNCTION_TRACER`, `CONFIG_DYNAMIC_FTRACE`, and `CONFIG_FUNCTION_GRAPH_TRACER` branches.

It intentionally has no include list beyond its guard. The leading comment says not to include it directly, implying inclusion should be through tracing implementation files with appropriate context.

## Integration Points

Primary consumers are implementation files in `kernel/trace`, especially `ftrace.c` and graph-tracing code that needs to coordinate with ftrace internals. The header joins generic trace array setup, graph tracing PID updates, and ftrace ops lifecycle management.

The fallback macros are important integration points for code that must compile both with and without dynamic ftrace. They preserve the startup/shutdown naming contract while reducing behavior to static tracing registration.

## Risks

Because this is an internal header, API misuse is easy if included from unrelated code. The fallback macro behavior is less capable than the dynamic implementation: it does not patch call sites, perform hash accounting, or enforce the same dynamic constraints.

The macros evaluate `ops` more than once only through `(ops)` uses after the register call, so callers should still avoid side-effect expressions. The non-dynamic `ftrace_ops_test()` always returning true can hide assumptions in code that expects filtering to happen there.

Graph-related definitions collapse to no-ops or zero when graph tracing is not built. Callers must not rely on side effects from `fgraph_update_pid_func()` unless the relevant configs are enabled.

## Test/Build Signals

Build signals are primarily configuration matrix coverage: `CONFIG_FUNCTION_TRACER` off, function tracer on with dynamic ftrace off, dynamic ftrace on, graph tracer on/off. Successful compilation validates that callers have the required declarations in scope before including this header.

Runtime behavior is indirectly tested through ftrace ops registration, tracefs filter changes, function graph tracing, and PID filter updates. In non-dynamic builds, tests should confirm startup registers callbacks and sets `FTRACE_OPS_FL_ENABLED`, while shutdown unregisters and clears it.
