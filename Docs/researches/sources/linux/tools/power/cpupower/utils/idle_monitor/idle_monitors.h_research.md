# Research: sources/linux/tools/power/cpupower/utils/idle_monitor/idle_monitors.h

## Purpose
This header declares all cpupower idle monitor objects and the aggregate `all_monitors` array used by the monitor command.

## Important APIs/Data Structures
It defines `DEF(x)` as an extern declaration for `x_monitor`, includes `idle_monitors.def`, then undefines `DEF`. It also declares `extern struct cpuidle_monitor *all_monitors[]`.

## Control Flow
There is no runtime flow. It provides declarations that allow monitor implementations and `cpupower-monitor.c` to share the same monitor registry.

## Dependencies
It depends on `idle_monitors.def` and on `struct cpuidle_monitor` being visible in translation units that include it through the broader monitor header include order.

## Integration Points
`cpupower-monitor.h` includes this header, and `cpupower-monitor.c` uses the same definition list to instantiate `all_monitors`.

## Risks
The include relationship is somewhat circular: `cpupower-monitor.h` includes `idle_monitors.h` before defining `struct cpuidle_monitor`, relying on pointer-only declarations being acceptable. Macro-list maintenance mistakes can break declarations and array initialization together.

## Test/Build Signals
A successful build validates that every listed monitor has a matching object. Runtime `cpupower monitor -l` validates that the array built from these declarations can be traversed safely.
