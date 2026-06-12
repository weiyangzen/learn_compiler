# Research: sources/linux/drivers/cpuidle/governor.c

## Purpose
Owns cpuidle governor registration and governor switching, including selection of the default governor and computation of effective latency constraints.

## Important APIs/Data Structures
- `param_governor`: boot/module parameter buffer for governor selection.
- `cpuidle_governors`, `cpuidle_curr_governor`, `cpuidle_prev_governor`: global governor registry and current/previous selections.
- `cpuidle_find_governor()`, `cpuidle_switch_governor()`, `cpuidle_register_governor()`: key lifecycle APIs.
- `cpuidle_governor_latency_req()`: combines per-device and global PM QoS latency constraints.

## Control Flow
Governors register through `cpuidle_register_governor()`, which validates the object, skips registration when cpuidle is disabled, adds it to the global list under `cpuidle_lock`, and may immediately switch to it if it matches the parameter or outranks the current governor. Governor switches temporarily uninstall the idle handler, disable all currently detected devices, swap `cpuidle_curr_governor`, re-enable devices under the new governor, and reinstall the idle handler.

## Dependencies
Depends on cpuidle core globals, CPU device lookup, PM QoS interfaces, and the device list managed by `cpuidle.c`.

## Integration Points
All cpuidle governors in `governors/` register through this file. The cpuidle core uses the active governor object for state selection and reflection. Driver registration code also consults this file when applying driver-preferred governors.

## Risks
Governor switching touches every registered device, so partial failures in device enable callbacks can leave the system in a narrower-than-expected state set. The current implementation assumes callers hold `cpuidle_lock` for `cpuidle_find_governor()` and `cpuidle_switch_governor()`.

## Test/Build Signals
Useful signals are successful governor registration messages, correct honoring of the `governor=` parameter, and PM QoS latency propagation through `cpuidle_governor_latency_req()`.
