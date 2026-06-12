# Research: sources/linux/drivers/cpuidle/driver.c

## Purpose
Implements cpuidle driver registration and lookup. It owns the mapping from CPUs to `cpuidle_driver` instances, normalizes state timing metadata, and manages broadcast-timer enablement for drivers whose states stop local timers.

## Important APIs/Data Structures
- `cpuidle_driver_lock`: spinlock guarding driver registration changes.
- `__cpuidle_get_cpu_driver()`, `__cpuidle_set_driver()`, `__cpuidle_unset_driver()`: per-CPU or global driver bookkeeping depending on `CONFIG_CPU_IDLE_MULTIPLE_DRIVERS`.
- `__cpuidle_driver_init()`: computes `target_residency_ns`, `exit_latency_ns`, and `drv->bctimer`.
- `cpuidle_register_driver()`, `cpuidle_unregister_driver()`, `cpuidle_get_driver()`, `cpuidle_get_cpu_driver()`, `cpuidle_driver_state_disabled()`: exported lifecycle and query APIs.

## Control Flow
Registration validates the driver, verifies coupled-state constraints, refuses registration if cpuidle is disabled, initializes default CPU masks and timing fields, assigns the driver to CPUs, and enables broadcast-timer mode on the driver's mask when needed. The public registration wrapper can also switch to a driver-preferred governor when no explicit governor parameter overrides it. Unregistration reverses broadcast-timer setup, drops the mapping, and may restore the previous governor.

## Dependencies
Depends on cpuidle core globals from `cpuidle.h`, CPU masks, scheduler helpers, tick broadcast support, and the governor list/switch logic.

## Integration Points
Platform drivers call `cpuidle_register_driver()` or the higher-level `cpuidle_register()`. The cpuidle core asks this file for the active driver per CPU. State disable requests from platform code feed through `cpuidle_driver_state_disabled()` to update per-device disable masks.

## Risks
The dual-mode implementation for single-driver versus multiple-driver kernels means CPU-mask assumptions are important. Timing normalization also hides driver input errors by converting between microseconds and nanoseconds, so inconsistent metadata can slip through except for the residency warning.

## Test/Build Signals
Exports several GPL symbols used by platform drivers. Relevant build/runtime coverage includes single-driver and multiple-driver configs, broadcast-timer states, and state disabling after registration.
