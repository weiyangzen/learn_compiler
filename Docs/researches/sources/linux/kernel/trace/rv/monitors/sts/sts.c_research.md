# Research: sources/linux/kernel/trace/rv/monitors/sts/sts.c

## Purpose
Implements the runtime side of the `sts` deterministic per-CPU scheduler monitor; it checks scheduler and task-switch relationships, including IRQ-disabled scheduling and at most one switch per scheduler call.

## Important APIs/Data Structures
- `rv_this` or monitor-specific `struct rv_monitor` entry names the tracefs monitor `sts` and exposes enable/disable callbacks.
- Event handlers map tracepoints to monitor events: irq_disable, irq_enable, irq_entry, sched_switch, schedule_entry, schedule_exit.
- Runtime type: uses `RV_MON_PER_CPU`; IRQ, scheduler, and optional local APIC vector events drive the automaton.
- Trace probes used by this source: irq_disable, irq_enable, irq_handler_entry, sched_switch, sched_entry_tp, sched_exit_tp, x86 local APIC vector irq tracepoints when enabled.

## Control Flow
- `enable_sts()` initializes the DA/HA/LTL monitor runtime and attaches trace probes: irq_disable, irq_enable, irq_handler_entry, sched_switch, sched_entry_tp, sched_exit_tp, x86 local APIC vector irq tracepoints when enabled.
- Each tracepoint handler translates kernel tracepoint payloads into `sts` automaton events or LTL atom changes.
- `disable_sts()` detaches the same trace probes, clears the enabled flag where applicable, and destroys runtime monitor state.
- `register_sts()` registers the monitor under the sched container; module exit unregisters it.

## Dependencies
- `RV`, `TRACE_IRQFLAGS`, and `RV_MON_SCHED`
- `trace/events/irq.h`, `trace/events/preemptirq.h`, scheduler tracepoints, and optional `asm/trace/irq_vectors.h`

## Integration Points
- Registers with the RV core under the sched container.
- Uses the generated `sts.h` automaton or LTL state code and the `sts_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- TRACE_IRQFLAGS adds tracing overhead
- architecture-specific vector IRQ tracepoints affect coverage
- this monitor is sensitive to exact scheduler instrumentation ordering

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `sts` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
