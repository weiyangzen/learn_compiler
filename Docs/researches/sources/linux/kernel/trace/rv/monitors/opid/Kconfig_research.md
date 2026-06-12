# Research: sources/linux/kernel/trace/rv/monitors/opid/Kconfig

## Purpose
Defines the Kconfig entry for the `opid` hybrid per-CPU scheduler monitor. The option controls whether the monitor is built and documents the monitor's intended runtime-verification property.

## Important APIs/Data Structures
- `config RV_MON_OPID` is the build symbol for this monitor.
- `depends on` constraints include `RV` and `RV_MON_SCHED`.
- `select` behavior: HA_MON_EVENTS_IMPLICIT.
- The help text describes the monitor purpose: it checks that wakeup and need-resched operations occur with interrupts disabled, and for waking also with preemption disabled.

## Control Flow
- Kconfig has no executable control flow; it contributes build-time dependency resolution and default selection.
- When the symbol is enabled, the matching monitor source and trace-event snippets are compiled into the kernel or module according to the surrounding build rules.
- The option ties this monitor to its parent grouping: sched container.

## Dependencies
- `RV` and `RV_MON_SCHED`
- `rv/ha_monitor.h`, scheduler tracepoints, and preemption/IRQ state helpers

## Integration Points
- Integrates with the RV monitor build and trace-event configuration selected by this symbol.
- Users enabling `RV_MON_OPID` get the tracefs monitor named `opid` when the module registers successfully.

## Risks
- Incorrect dependencies can compile a monitor without the tracepoints or runtime framework it requires.
- Defaults affect production observability and overhead, especially for monitors requiring IRQ/preempt tracing.

## Test/Build Signals
- Build signal is the visibility and successful selection of `RV_MON_OPID` with all dependencies satisfied.
- Runtime signal is successful registration of the `opid` monitor and availability of its tracefs files when built.
