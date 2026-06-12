# Research: sources/linux/kernel/trace/rv/monitors/snroc/snroc.c

## Purpose
Implements the runtime side of the `snroc` deterministic per-task scheduler monitor; it checks that `sched_set_state` for a task happens only from that task's own execution context.

## Important APIs/Data Structures
- `rv_this` or monitor-specific `struct rv_monitor` entry names the tracefs monitor `snroc` and exposes enable/disable callbacks.
- Event handlers map tracepoints to monitor events: sched_set_state, sched_switch_in, sched_switch_out.
- Runtime type: uses `RV_MON_PER_TASK`; switch events move each task between own and other contexts.
- Trace probes used by this source: sched_set_state_tp, sched_switch.

## Control Flow
- `enable_snroc()` initializes the DA/HA/LTL monitor runtime and attaches trace probes: sched_set_state_tp, sched_switch.
- Each tracepoint handler translates kernel tracepoint payloads into `snroc` automaton events or LTL atom changes.
- `disable_snroc()` detaches the same trace probes, clears the enabled flag where applicable, and destroys runtime monitor state.
- `register_snroc()` registers the monitor under the sched container; module exit unregisters it.

## Dependencies
- `RV` and `RV_MON_SCHED`
- `trace/events/sched.h`, scheduler container, and `rv/da_monitor.h`

## Integration Points
- Registers with the RV core under the sched container.
- Uses the generated `snroc.h` automaton or LTL state code and the `snroc_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- task attribution depends on the target task passed by scheduler tracepoints
- switch-in/out ordering must be preserved for the per-task automaton to mirror context accurately

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `snroc` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
