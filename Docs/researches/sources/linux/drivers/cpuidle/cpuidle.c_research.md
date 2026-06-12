# Research: sources/linux/drivers/cpuidle/cpuidle.c

## Purpose
This is the cpuidle core: it tracks registered devices, installs/uninstalls cpuidle operation, selects/enters states through the active governor, maintains usage statistics, and exposes the high-level register/unregister helpers most platform drivers use.

## Important APIs/Data Structures
- Per-CPU `cpuidle_devices` and `cpuidle_dev`: current registered device pointer and default device storage.
- `cpuidle_enter_state()`, `cpuidle_enter()`, `cpuidle_select()`, `cpuidle_reflect()`: core selection/entry/accounting pipeline.
- `cpuidle_register_device()`, `cpuidle_unregister_device()`, `cpuidle_register()`, `cpuidle_unregister()`: main lifecycle APIs.
- `cpuidle_enter_s2idle()`: suspend-to-idle specific deepest-state entry path.
- `cpuidle_poll_time()`: computes polling duration thresholds for state 0.

## Control Flow
Initialization only adds the global cpuidle sysfs interface. Platform drivers then register drivers and devices; device registration initializes usage flags, publishes sysfs, enables the governor, and installs the idle handler when at least one device is active. On each idle loop, the governor selects a state, `cpuidle_enter()` dispatches coupled or normal entry, and `cpuidle_enter_state()` handles timer-broadcast setup, RCU/context tracking, tracepoints, IRQ-state verification, residency accounting, and miss statistics (`above`, `below`, `rejected`). Suspend-to-idle bypasses the normal governor path and picks the deepest eligible `enter_s2idle` state under a latency limit.

## Dependencies
Depends on scheduler idle hooks, tracepoints, timer-broadcast/nohz code, PM QoS, suspend support, context tracking, the coupled-idle framework, and sysfs helpers declared in `cpuidle.h`.

## Integration Points
This file is the central integration point for cpuidle drivers, governors, sysfs, and suspend. It calls into the current governor for selection/reflect, into driver-provided state callbacks for actual hardware entry, and into sysfs helpers when devices are enabled or disabled.

## Risks
The core assumes driver metadata is coherent: exit latency should not exceed target residency, state callbacks must preserve IRQ-state contracts, and coupled-state correctness is delegated to architecture code. The enable/disable/register paths combine locking, sysfs lifetime, and per-CPU state, so partial failures are sensitive. Incorrect `CPUIDLE_FLAG_*` usage by drivers can break timer handling or RCU accounting.

## Test/Build Signals
Built unconditionally as core cpuidle infrastructure with `core_initcall(cpuidle_init)`. Module parameters `off` and `governor` alter runtime behavior. Useful signals are successful sysfs creation, governor registration, per-device enablement, and tracepoint/statistics updates after idle transitions.
