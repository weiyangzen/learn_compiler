# Research: sources/linux/include/linux/ftrace_irq.h

## Purpose
This header provides lightweight hooks for ftrace-aware NMI enter and exit notifications used by latency tracers. It isolates optional hwlat and osnoise callbacks from generic NMI entry paths.

## Important APIs/Data Structures
The public API is `ftrace_nmi_enter()` and `ftrace_nmi_exit()`. When enabled, they reference `trace_hwlat_callback_enabled`, `trace_hwlat_callback()`, `trace_osnoise_callback_enabled`, and `trace_osnoise_callback()`.

## Control Flow
On NMI entry, the inline helper checks enabled flags and calls active tracer callbacks with `true`. On NMI exit, it repeats the same checks with `false`. If neither relevant tracer is configured, the helpers compile to empty inline functions.

## Dependencies
The header depends only on configuration symbols for `CONFIG_HWLAT_TRACER` and `CONFIG_OSNOISE_TRACER`, plus the external tracer symbols declared under those configurations.

## Integration Points
Architecture or generic interrupt/NMI entry code can include this header and call the helpers without depending directly on tracer internals. The hwlat and osnoise tracers provide the callback symbols.

## Risks
Callbacks execute in NMI context, so they must be non-blocking and NMI-safe. The enabled booleans are checked without explicit locking in this header, so callback providers must manage concurrency and teardown safety.

## Test/Build Signals
Compile with no tracers, each tracer independently, and both enabled. Runtime signals are hwlat/osnoise trace activity around NMI entry/exit and absence of overhead or unresolved symbols when tracers are disabled.
