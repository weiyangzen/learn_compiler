# Research: sources/linux/kernel/trace/rv/monitors/nomiss/nomiss.c

## Purpose
Implements the runtime side of the `nomiss` hybrid per-object deadline monitor; it checks that supported deadline entities run to completion before their deadline plus the configurable tardiness threshold.

## Important APIs/Data Structures
- `rv_this` or monitor-specific `struct rv_monitor` entry names the tracefs monitor `nomiss` and exposes enable/disable callbacks.
- Event handlers map tracepoints to monitor events: dl_replenish, dl_server_idle, dl_server_stop, dl_throttle, sched_switch_in, sched_switch_suspend, sched_wakeup.
- Runtime type: uses `RV_MON_PER_OBJ`, `HA_TIMER_WHEEL`, explicit deadline-entity ids, and `struct sched_dl_entity *` targets.
- Trace probes used by this source: sched_dl_replenish_tp, sched_dl_throttle_tp, sched_dl_server_stop_tp, sched_switch, sched_wakeup, sys_enter, task_newtask, sched_process_exit.

## Control Flow
- `enable_nomiss()` initializes the DA/HA/LTL monitor runtime and attaches trace probes: sched_dl_replenish_tp, sched_dl_throttle_tp, sched_dl_server_stop_tp, sched_switch, sched_wakeup, sys_enter, task_newtask, sched_process_exit.
- Each tracepoint handler translates kernel tracepoint payloads into `nomiss` automaton events or LTL atom changes.
- `disable_nomiss()` detaches the same trace probes, clears the enabled flag where applicable, and destroys runtime monitor state.
- `register_nomiss()` registers the monitor under the deadline container; module exit unregisters it.

## Dependencies
- `RV`, `HAVE_SYSCALL_TRACEPOINTS`, and `RV_MON_DEADLINE`
- `rv/ha_monitor.h`, deadline helpers, syscall argument decoding, scheduler deadline tracepoints, and task lifecycle tracepoints

## Integration Points
- Registers with the RV core under the deadline container.
- Uses the generated `nomiss.h` automaton or LTL state code and the `nomiss_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- deadline server ids are negative per-CPU ids, so identity handling must stay aligned with `deadline.h`
- the monitor avoids auto-allocation on scheduler switch paths because allocation from those tracepoints can deadlock
- threshold tuning changes false-positive sensitivity for overloaded deadline systems

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `nomiss` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
