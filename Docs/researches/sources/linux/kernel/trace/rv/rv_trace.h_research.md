# Research: sources/linux/kernel/trace/rv/rv_trace.h

## Purpose
Defines the tracepoint classes and per-monitor trace events used by RV deterministic, hybrid, and LTL monitors.

## Important APIs/Data Structures
- `event_da_monitor` and `error_da_monitor` are implicit-id DA event/error classes.
- `event_da_monitor_id`, `error_da_monitor_id`, and `error_env_da_monitor_id` carry monitor ids for per-task or per-object monitors.
- `event_ltl_monitor_id` and `error_ltl_monitor_id` report LTL task state, atom sets, next states, and violations.
- `rv_retries_error` is an optional maintenance tracepoint for DA retry exhaustion.

## Control Flow
- Kconfig conditionals include only trace snippets for monitor families whose event classes are enabled.
- Each monitor-specific `_trace.h` file binds the common event class to a concrete event name such as `event_wip` or `error_sleep`.
- The header terminates with `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `trace/define_trace.h` so it can instantiate tracepoints when included with `CREATE_TRACE_POINTS`.

## Dependencies
- Includes public RV definitions and tracepoint APIs.
- Depends on the monitor snippet headers listed in this file and on the corresponding `CONFIG_*` symbols.

## Integration Points
- `rv.c` includes this with `CREATE_TRACE_POINTS` when RV monitor events are enabled.
- Monitor runtimes use the generated events through DA/HA/LTL framework macros to expose transitions and violations in ftrace.

## Risks
- New monitors must be added in the correct Kconfig event-class block or their trace events will not be defined.
- The id/no-id and DA/HA/LTL class choice must match the monitor runtime type.

## Test/Build Signals
- Build signal is successful tracepoint generation for selected monitor combinations.
- Runtime signal is visible `rv:*` events showing transitions, environment guard errors, LTL violations, and optional retry errors.
