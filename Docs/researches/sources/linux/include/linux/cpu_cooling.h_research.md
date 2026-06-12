# Research: sources/linux/include/linux/cpu_cooling.h

## Purpose
This header declares thermal cooling device registration for CPU frequency and CPU idle mechanisms. It lets thermal zones throttle CPU performance or idle behavior through common thermal framework devices.

## Important APIs/data structures
The main APIs are `cpufreq_cooling_register()`, `cpufreq_cooling_unregister()`, `of_cpufreq_cooling_register()`, and `cpuidle_cooling_register()`. The header references `struct cpufreq_policy`, `struct cpuidle_driver`, and `struct thermal_cooling_device`.

## Control flow
When CPU frequency thermal support is enabled, a cpufreq policy can be registered as a cooling device and later unregistered. Device-tree systems can use the OF variant to bind cooling behavior from firmware data. CPU idle thermal support registers idle drivers for thermal mitigation. Disabled configurations return `ERR_PTR(-ENOSYS)`, `NULL`, or no-op stubs.

## Dependencies
It includes Open Firmware and thermal framework headers and forward-declares cpufreq/cpuidle types to avoid coupling to full policy definitions.

## Integration points
The file connects cpufreq drivers, cpuidle drivers, device tree thermal descriptions, and the thermal governor/cooling device framework.

## Risks
Callers must handle stub return values correctly, especially `ERR_PTR(-ENOSYS)` for cpufreq registration and `NULL` from OF registration. Registration lifetime must match policy or driver lifetime to avoid dangling thermal devices.

## Test/build signals
Relevant builds enable `CONFIG_CPU_FREQ_THERMAL` and `CONFIG_CPU_IDLE_THERMAL`. Runtime signals include cooling device creation under thermal sysfs, correct DT binding behavior, and successful unregister on policy or driver teardown.
