# Research: sources/linux/kernel/trace/rv/monitors/sco/sco.c

## Purpose
Implements the runtime side of the `sco` deterministic per-CPU scheduler monitor; it checks that `sched_set_state` only happens in thread context, not while the scheduler is executing.

## Important APIs/Data Structures
- `rv_this` or monitor-specific `struct rv_monitor` entry names the tracefs monitor `sco` and exposes enable/disable callbacks.
- Event handlers map tracepoints to monitor events: sched_set_state, schedule_entry, schedule_exit.
- Runtime type: uses `RV_MON_PER_CPU` and implicit DA events for context-level scheduler state.
- Trace probes used by this source: sched_set_state_tp, sched_entry_tp, sched_exit_tp.

## Control Flow
- `enable_sco()` initializes the DA/HA/LTL monitor runtime and attaches trace probes: sched_set_state_tp, sched_entry_tp, sched_exit_tp.
- Each tracepoint handler translates kernel tracepoint payloads into `sco` automaton events or LTL atom changes.
- `disable_sco()` detaches the same trace probes, clears the enabled flag where applicable, and destroys runtime monitor state.
- `register_sco()` registers the monitor under the sched container; module exit unregisters it.

## Dependencies
- `RV` and `RV_MON_SCHED`
- `rv/da_monitor.h`, scheduler instrumentation tracepoints, and the scheduler container monitor

## Integration Points
- Registers with the RV core under the sched container.
- Uses the generated `sco.h` automaton or LTL state code and the `sco_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- depends on scheduler instrumentation entry/exit tracepoints being balanced
- implicit per-CPU state can flag ordering bugs without identifying a specific task

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `sco` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
