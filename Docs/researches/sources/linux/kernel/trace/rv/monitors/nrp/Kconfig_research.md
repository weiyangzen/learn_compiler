# Research: sources/linux/kernel/trace/rv/monitors/nrp/Kconfig

## Purpose
Defines the Kconfig entry for the `nrp` deterministic per-task scheduler monitor. The option controls whether the monitor is built and documents the monitor's intended runtime-verification property.

## Important APIs/Data Structures
- `config RV_MON_NRP` is the build symbol for this monitor.
- `depends on` constraints include `RV` and `RV_MON_SCHED`; defaults off on ARM64.
- `select` behavior: DA_MON_EVENTS_ID.
- The help text describes the monitor purpose: it checks that rescheduling and preemption paths are preceded by need-resched or interrupt activity.

## Control Flow
- Kconfig has no executable control flow; it contributes build-time dependency resolution and default selection.
- When the symbol is enabled, the matching monitor source and trace-event snippets are compiled into the kernel or module according to the surrounding build rules.
- The option ties this monitor to its parent grouping: sched container.

## Dependencies
- `RV` and `RV_MON_SCHED`; defaults off on ARM64
- `trace/events/irq.h`, `trace/events/sched.h`, optional `asm/trace/irq_vectors.h`, and the scheduler container monitor

## Integration Points
- Integrates with the RV monitor build and trace-event configuration selected by this symbol.
- Users enabling `RV_MON_NRP` get the tracefs monitor named `nrp` when the module registers successfully.

## Risks
- Incorrect dependencies can compile a monitor without the tracepoints or runtime framework it requires.
- Defaults affect production observability and overhead, especially for monitors requiring IRQ/preempt tracing.

## Test/Build Signals
- Build signal is the visibility and successful selection of `RV_MON_NRP` with all dependencies satisfied.
- Runtime signal is successful registration of the `nrp` monitor and availability of its tracefs files when built.
