# Research: sources/linux/kernel/trace/rv/monitors/nrp/nrp.c

## Purpose
Implements the runtime side of the `nrp` deterministic per-task scheduler monitor; it checks that rescheduling and preemption paths are preceded by need-resched or interrupt activity.

## Important APIs/Data Structures
- `rv_this` or monitor-specific `struct rv_monitor` entry names the tracefs monitor `nrp` and exposes enable/disable callbacks.
- Event handlers map tracepoints to monitor events: irq_entry, sched_need_resched, schedule_entry, schedule_entry_preempt.
- Runtime type: uses `RV_MON_PER_TASK` and `rv/da_monitor.h` with task identity supplied by the current or target task.
- Trace probes used by this source: irq_handler_entry, sched_set_need_resched_tp, sched_entry_tp, x86 local APIC vector irq tracepoints when enabled.

## Control Flow
- `enable_nrp()` initializes the DA/HA/LTL monitor runtime and attaches trace probes: irq_handler_entry, sched_set_need_resched_tp, sched_entry_tp, x86 local APIC vector irq tracepoints when enabled.
- Each tracepoint handler translates kernel tracepoint payloads into `nrp` automaton events or LTL atom changes.
- `disable_nrp()` detaches the same trace probes, clears the enabled flag where applicable, and destroys runtime monitor state.
- `register_nrp()` registers the monitor under the sched container; module exit unregisters it.

## Dependencies
- `RV` and `RV_MON_SCHED`; defaults off on ARM64
- `trace/events/irq.h`, `trace/events/sched.h`, optional `asm/trace/irq_vectors.h`, and the scheduler container monitor

## Integration Points
- Registers with the RV core under the sched container.
- Uses the generated `nrp.h` automaton or LTL state code and the `nrp_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- architecture-specific vector IRQ coverage can differ outside x86
- starting on need-resched intentionally simplifies the state model but can over-approximate exact system state
- the Kconfig marks ARM64 unstable

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `nrp` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
