# Research: sources/linux/kernel/trace/rv/monitors/stall/stall.c

## Purpose
Implements the runtime side of the `stall` hybrid per-task scheduler sample monitor; it identifies tasks that remain enqueued without running longer than the configurable jiffies threshold.

## Important APIs/Data Structures
- `rv_this` or monitor-specific `struct rv_monitor` entry names the tracefs monitor `stall` and exposes enable/disable callbacks.
- Event handlers map tracepoints to monitor events: sched_switch_in, sched_switch_preempt, sched_switch_wait, sched_wakeup.
- Runtime type: uses `RV_MON_PER_TASK`, `HA_TIMER_WHEEL`, and a jiffies clock invariant on the enqueued state.
- Trace probes used by this source: sched_switch, sched_wakeup.

## Control Flow
- `enable_stall()` initializes the DA/HA/LTL monitor runtime and attaches trace probes: sched_switch, sched_wakeup.
- Each tracepoint handler translates kernel tracepoint payloads into `stall` automaton events or LTL atom changes.
- `disable_stall()` detaches the same trace probes, clears the enabled flag where applicable, and destroys runtime monitor state.
- `register_stall()` registers the monitor as a top-level monitor; module exit unregisters it.

## Dependencies
- `RV` and `HA_MON_EVENTS_ID`
- `trace/events/sched.h` and `rv/ha_monitor.h`

## Integration Points
- Registers with the RV core as a top-level monitor.
- Uses the generated `stall.h` automaton or LTL state code and the `stall_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- `threshold_jiffies` controls sensitivity and defaults to 1000
- resetting the clock on wakeup/preempt transitions must stay aligned with the generated automaton

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `stall` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
