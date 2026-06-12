# Research: sources/linux/kernel/trace/rv/monitors/wwnr/wwnr.c

## Purpose
Implements the runtime side of the `wwnr` deterministic per-task sample monitor; it illustrates per-task wakeup-while-not-running monitoring and intentionally provides a model used to test reactors.

## Important APIs/Data Structures
- `rv_this` or monitor-specific `struct rv_monitor` entry names the tracefs monitor `wwnr` and exposes enable/disable callbacks.
- Event handlers map tracepoints to monitor events: switch_in, switch_out, wakeup.
- Runtime type: uses `RV_MON_PER_TASK`; task identity in trace events is the pid noted by the trace header.
- Trace probes used by this source: sched_switch, sched_wakeup.

## Control Flow
- `enable_wwnr()` initializes the DA/HA/LTL monitor runtime and attaches trace probes: sched_switch, sched_wakeup.
- Each tracepoint handler translates kernel tracepoint payloads into `wwnr` automaton events or LTL atom changes.
- `disable_wwnr()` detaches the same trace probes, clears the enabled flag where applicable, and destroys runtime monitor state.
- `register_wwnr()` registers the monitor as a top-level monitor; module exit unregisters it.

## Dependencies
- `RV` and `DA_MON_EVENTS_ID`
- `trace/events/sched.h` and `rv/da_monitor.h`

## Integration Points
- Registers with the RV core as a top-level monitor.
- Uses the generated `wwnr.h` automaton or LTL state code and the `wwnr_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- the Kconfig explicitly says the model is broken on purpose for reactor testing
- reports from this monitor should not be interpreted as a production scheduler correctness proof

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `wwnr` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
