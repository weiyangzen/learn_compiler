# Research: sources/linux/kernel/trace/rv/monitors/snep/snep.c

## Purpose
Implements the runtime side of the `snep` deterministic per-CPU scheduler monitor; it checks that schedule does not enable preemption while still in scheduling context.

## Important APIs/Data Structures
- `rv_this` or monitor-specific `struct rv_monitor` entry names the tracefs monitor `snep` and exposes enable/disable callbacks.
- Event handlers map tracepoints to monitor events: preempt_disable, preempt_enable, schedule_entry, schedule_exit.
- Runtime type: uses `RV_MON_PER_CPU` with implicit DA state transitions.
- Trace probes used by this source: preempt_disable, preempt_enable, sched_entry_tp, sched_exit_tp.

## Control Flow
- `enable_snep()` initializes the DA/HA/LTL monitor runtime and attaches trace probes: preempt_disable, preempt_enable, sched_entry_tp, sched_exit_tp.
- Each tracepoint handler translates kernel tracepoint payloads into `snep` automaton events or LTL atom changes.
- `disable_snep()` detaches the same trace probes, clears the enabled flag where applicable, and destroys runtime monitor state.
- `register_snep()` registers the monitor under the sched container; module exit unregisters it.

## Dependencies
- `RV`, `TRACE_PREEMPT_TOGGLE`, and `RV_MON_SCHED`
- `trace/events/preemptirq.h`, scheduler instrumentation, and `rv/da_monitor.h`

## Integration Points
- Registers with the RV core under the sched container.
- Uses the generated `snep.h` automaton or LTL state code and the `snep_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- state name `scheduling_contex` is generated as-is and external trace decoding should not silently rename it
- requires preempt toggle tracing and balanced scheduler entry/exit probes

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `snep` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
