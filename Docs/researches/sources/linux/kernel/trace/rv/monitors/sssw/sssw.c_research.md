# Research: sources/linux/kernel/trace/rv/monitors/sssw/sssw.c

## Purpose
Implements the runtime side of the `sssw` deterministic per-task scheduler monitor; it checks that transitions to sleepable state lead to sleeping and that sleeping tasks return through wakeup or signal paths.

## Important APIs/Data Structures
- `rv_this` or monitor-specific `struct rv_monitor` entry names the tracefs monitor `sssw` and exposes enable/disable callbacks.
- Event handlers map tracepoints to monitor events: sched_set_state_runnable, sched_set_state_sleepable, sched_switch_blocking, sched_switch_in, sched_switch_preempt, sched_switch_suspend, sched_switch_yield, sched_wakeup, signal_deliver.
- Runtime type: uses `RV_MON_PER_TASK`; state events are derived from task state, switch reason, wakeup, and signal delivery tracepoints.
- Trace probes used by this source: sched_set_state_tp, sched_switch, sched_wakeup, signal_deliver.

## Control Flow
- `enable_sssw()` initializes the DA/HA/LTL monitor runtime and attaches trace probes: sched_set_state_tp, sched_switch, sched_wakeup, signal_deliver.
- Each tracepoint handler translates kernel tracepoint payloads into `sssw` automaton events or LTL atom changes.
- `disable_sssw()` detaches the same trace probes, clears the enabled flag where applicable, and destroys runtime monitor state.
- `register_sssw()` registers the monitor under the sched container; module exit unregisters it.

## Dependencies
- `RV` and `RV_MON_SCHED`
- `trace/events/sched.h`, `trace/events/signal.h`, and `rv/da_monitor.h`

## Integration Points
- Registers with the RV core under the sched container.
- Uses the generated `sssw.h` automaton or LTL state code and the `sssw_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- special handling of `TASK_RTLOCK_WAIT` acknowledges racy blocking conditions
- wakeup can start monitoring in signal-wakeup state even if the system is already runnable

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `sssw` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
