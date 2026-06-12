# Research: sources/linux/kernel/trace/rv/monitors/opid/opid.c

## Purpose
Implements the runtime side of the `opid` hybrid per-CPU scheduler monitor; it checks that wakeup and need-resched operations occur with interrupts disabled, and for waking also with preemption disabled.

## Important APIs/Data Structures
- `rv_this` or monitor-specific `struct rv_monitor` entry names the tracefs monitor `opid` and exposes enable/disable callbacks.
- Event handlers map tracepoints to monitor events: sched_need_resched, sched_waking.
- Runtime type: uses `RV_MON_PER_CPU` with hybrid guard checks sampled from `irqs_disabled()` and `preempt_count()`.
- Trace probes used by this source: sched_set_need_resched_tp, sched_waking.

## Control Flow
- `enable_opid()` initializes the DA/HA/LTL monitor runtime and attaches trace probes: sched_set_need_resched_tp, sched_waking.
- Each tracepoint handler translates kernel tracepoint payloads into `opid` automaton events or LTL atom changes.
- `disable_opid()` detaches the same trace probes, clears the enabled flag where applicable, and destroys runtime monitor state.
- `register_opid()` registers the monitor under the sched container; module exit unregisters it.

## Dependencies
- `RV` and `RV_MON_SCHED`
- `rv/ha_monitor.h`, scheduler tracepoints, and preemption/IRQ state helpers

## Integration Points
- Registers with the RV core under the sched container.
- Uses the generated `opid.h` automaton or LTL state code and the `opid_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- preemption tracing itself can increment the preempt count, so the guard has a special CONFIG_PREEMPTION adjustment
- implicit per-CPU trace events do not carry a task id, which is intentional but limits attribution

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `opid` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
