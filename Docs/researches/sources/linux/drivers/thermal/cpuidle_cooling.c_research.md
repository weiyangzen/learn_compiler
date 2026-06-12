# Research: sources/linux/drivers/thermal/cpuidle_cooling.c

## Purpose
This file implements thermal cooling devices using idle injection through cpuidle. It throttles CPUs by periodically forcing idle runtime rather than by lowering frequency.

## Important APIs/Data Structures
`struct cpuidle_cooling_device` stores the `idle_inject_device`, current state, maximum state, idle duration, and latency. The externally visible entry point is `cpuidle_cooling_register(struct cpuidle_driver *drv)`.

## Control Flow
`cpuidle_cooling_register()` scans CPUs, finds a `thermal-idle` child node, and registers one cooling device per matching node. Registration reads `duration-us` and `exit-latency-us`, creates an idle-injection device, and registers thermal cooling ops. `set_cur_state` converts the state to runtime/duration parameters and starts or updates idle injection.

## Dependencies
The implementation depends on cpuidle drivers, CPU OF nodes, idle injection, thermal cooling-device APIs, and DT properties for idle duration and latency.

## Integration Points
Device trees describe `thermal-idle` children under CPU nodes, and thermal zones bind those cooling devices through normal cooling maps.

## Risks
Bad duration or latency properties can cause excessive performance loss or ineffective cooling. Registration is best-effort across CPUs, so partial DT coverage can produce asymmetric throttling.

## Test/Build Signals
Build with cpuidle, idle injection, OF, and thermal cooling support. Runtime signals include registered idle cooling devices, state changes causing idle injection activity, and no probe errors for missing CPU nodes.
