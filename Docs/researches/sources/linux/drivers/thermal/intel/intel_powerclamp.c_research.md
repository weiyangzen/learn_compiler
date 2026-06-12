# Research: sources/linux/drivers/thermal/intel/intel_powerclamp.c

## Purpose
This driver registers a thermal cooling device that reduces package power by injecting idle time on selected CPUs. It uses package C-state residency feedback to adjust idle injection and meet a requested cooling state.

## Important APIs/Data Structures
`struct powerclamp_data` stores the target idle ratio, guard, window, count, and clamping state. `struct powerclamp_calibration_data` stores confidence and compensation data per target ratio. The driver uses the idle-inject framework, package C-state MSRs, module parameters `duration`, `cpumask`, `max_idle`, and `window_size`, and a debugfs calibration view.

## Control Flow
Module init verifies Intel MWAIT and package C-state counters, initializes the CPU mask, registers thermal cooling device `intel_powerclamp`, sets default duration/window, and creates debugfs. Setting cooling state above zero registers idle injection, calculates run/idle durations, starts injection, and optionally starts package C-state polling. The idle-inject update callback periodically measures actual package C-state ratio, updates compensation, decides whether to skip cycles, and adjusts durations. Setting state to zero stops and unregisters idle injection.

## Dependencies
The driver depends on x86 MWAIT, package C-state MSRs, CPU topology, the thermal cooling-device core, idle-inject namespace, debugfs, and module parameter infrastructure.

## Integration Points
Thermal governors can use the `intel_powerclamp` cooling device to request package-level power reduction. User space can tune parameters through module parameters and inspect calibration through debugfs.

## Risks
Changing CPU mask or max idle while clamping is active returns `-EAGAIN`. Full CPU-present masks are capped at 75% idle to avoid excessive system-wide forced idle. Calibration depends on package C-state counters and is disabled for non-full masks or multi-package/multi-die systems.

## Test/Build Signals
Runtime signals include the cooling device appearing, state changes starting/stopping idle injection, debugfs `intel_powerclamp/powerclamp_calib`, and package C-state ratio updates when polling is enabled.
