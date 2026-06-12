# Research: sources/linux/kernel/trace/rv/monitors/opid/opid_trace.h

## Purpose
Provides the monitor-specific trace event snippet for `opid`. It binds common RV trace event classes to concrete event names when `RV_MON_OPID` is enabled.

## Important APIs/Data Structures
- `event_opid` records successful monitor transitions.
- `error_opid` records unexpected events or LTL violations.
- Event classes used: `event_da_monitor` and `error_da_monitor`, plus `error_env_da_monitor`.
- The snippet is guarded by `#ifdef RV_MON_OPID`.

## Control Flow
- This header is included from `rv_trace.h` inside the matching event-class block.
- It declares trace events only when the monitor's Kconfig symbol is enabled.
- At runtime the DA/HA/LTL monitor framework emits these events after transition handling or violation detection.

## Dependencies
- Depends on `rv_trace.h` declaring the shared event classes before inclusion.
- Depends on the monitor Kconfig symbol `RV_MON_OPID` and the selected event class family `HA_MON_EVENTS_IMPLICIT`.

## Integration Points
- Connects the generic RV tracepoint infrastructure to the concrete `opid` monitor.
- The generated trace events are visible through ftrace/perf when RV monitor events are enabled.

## Risks
- The event class must match the monitor identity model; using an id-less class for per-task/per-object monitors would lose attribution.
- Environment-error events are required for hybrid monitors that can fail guards or invariants.

## Test/Build Signals
- Build signal is tracepoint generation succeeding for the configured monitor.
- Runtime signal is visible `event_opid` transitions and `error_opid` reports when the monitor detects violations.
