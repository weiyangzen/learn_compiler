# Research: sources/linux/include/linux/idle_inject.h

## Purpose
This header declares the idle-injection framework used to force selected CPUs into idle for thermal or power-management control. It exposes a small opaque-device API for registering CPUs, setting run/idle duty cycles, and starting or stopping injection.

## Important APIs/Data Structures
`struct idle_inject_device` is intentionally opaque. Registration APIs are `idle_inject_register(struct cpumask *cpumask)` and `idle_inject_register_full(struct cpumask *cpumask, bool (*update)(void))`. Runtime controls are `idle_inject_start()`, `idle_inject_stop()`, `idle_inject_set_duration()`, `idle_inject_get_duration()`, and `idle_inject_set_latency()`. Cleanup is handled by `idle_inject_unregister()`.

## Control Flow
A client registers a CPU mask, optionally provides an update callback, configures run and idle durations in microseconds, starts injection, and later stops/unregisters the device. The framework implementation owns scheduling and synchronization details behind the opaque handle.

## Dependencies
The header assumes `struct cpumask` and `bool` are available from normal kernel include context. Implementation dependencies are outside this header, likely involving CPU hotplug, timers, scheduler idle paths, and thermal/power governors.

## Integration Points
Thermal throttling, platform cooling devices, and power-management code can use this API to implement duty-cycle based CPU cooling. The `update` callback allows policy code to refresh injection decisions during operation.

## Risks
Invalid CPU masks, stale device handles after unregister, or aggressive run/idle durations can harm latency and throughput. Callers must stop injection before teardown paths that invalidate referenced policy state. Latency settings must be consistent with user-visible QoS expectations.

## Test/Build Signals
Build signals are thermal or power-management clients compiling against the opaque API. Runtime signals include correct registration/unregistration, expected duty cycle on target CPUs, no CPU-hotplug races, stop/start idempotence where required by callers, and latency measurements under load.
