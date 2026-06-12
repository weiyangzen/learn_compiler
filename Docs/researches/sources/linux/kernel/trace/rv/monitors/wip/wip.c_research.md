# Research: sources/linux/kernel/trace/rv/monitors/wip/wip.c

## Purpose
Implements the runtime side of the `wip` deterministic per-CPU sample monitor; it illustrates wakeup-in-preemptive monitoring and a limitation of preempt disable/enable trace events.

## Important APIs/Data Structures
- `rv_this` or monitor-specific `struct rv_monitor` entry names the tracefs monitor `wip` and exposes enable/disable callbacks.
- Event handlers map tracepoints to monitor events: preempt_disable, preempt_enable, sched_waking.
- Runtime type: uses `RV_MON_PER_CPU` with implicit DA events.
- Trace probes used by this source: preempt_enable, sched_waking, preempt_disable.

## Control Flow
- `enable_wip()` initializes the DA/HA/LTL monitor runtime and attaches trace probes: preempt_enable, sched_waking, preempt_disable.
- Each tracepoint handler translates kernel tracepoint payloads into `wip` automaton events or LTL atom changes.
- `disable_wip()` detaches the same trace probes, clears the enabled flag where applicable, and destroys runtime monitor state.
- `register_wip()` registers the monitor as a top-level monitor; module exit unregisters it.

## Dependencies
- `RV`, `TRACE_PREEMPT_TOGGLE`, and `DA_MON_EVENTS_IMPLICIT`
- `trace/events/preemptirq.h`, scheduler wake tracepoints, and `rv/da_monitor.h`

## Integration Points
- Registers with the RV core as a top-level monitor.
- Uses the generated `wip.h` automaton or LTL state code and the `wip_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- sample monitor intentionally demonstrates limitations around preempt tracepoints
- requires preempt-toggle tracepoint support

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `wip` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
