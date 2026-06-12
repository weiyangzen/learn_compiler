# Research: sources/linux/kernel/trace/rv/monitors/nomiss/Kconfig

## Purpose
Defines the Kconfig entry for the `nomiss` hybrid per-object deadline monitor. The option controls whether the monitor is built and documents the monitor's intended runtime-verification property.

## Important APIs/Data Structures
- `config RV_MON_NOMISS` is the build symbol for this monitor.
- `depends on` constraints include `RV`, `HAVE_SYSCALL_TRACEPOINTS`, and `RV_MON_DEADLINE`.
- `select` behavior: HA_MON_EVENTS_ID.
- The help text describes the monitor purpose: it checks that supported deadline entities run to completion before their deadline plus the configurable tardiness threshold.

## Control Flow
- Kconfig has no executable control flow; it contributes build-time dependency resolution and default selection.
- When the symbol is enabled, the matching monitor source and trace-event snippets are compiled into the kernel or module according to the surrounding build rules.
- The option ties this monitor to its parent grouping: deadline container.

## Dependencies
- `RV`, `HAVE_SYSCALL_TRACEPOINTS`, and `RV_MON_DEADLINE`
- `rv/ha_monitor.h`, deadline helpers, syscall argument decoding, scheduler deadline tracepoints, and task lifecycle tracepoints

## Integration Points
- Integrates with the RV monitor build and trace-event configuration selected by this symbol.
- Users enabling `RV_MON_NOMISS` get the tracefs monitor named `nomiss` when the module registers successfully.

## Risks
- Incorrect dependencies can compile a monitor without the tracepoints or runtime framework it requires.
- Defaults affect production observability and overhead, especially for monitors requiring IRQ/preempt tracing.

## Test/Build Signals
- Build signal is the visibility and successful selection of `RV_MON_NOMISS` with all dependencies satisfied.
- Runtime signal is successful registration of the `nomiss` monitor and availability of its tracefs files when built.
