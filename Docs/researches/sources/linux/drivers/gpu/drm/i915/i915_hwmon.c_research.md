# Research: sources/linux/drivers/gpu/drm/i915/i915_hwmon.c

## Purpose
This file registers i915 discrete-GPU hardware monitoring devices with the Linux hwmon subsystem. It exposes package temperature, voltage, power limits, rated power, critical power/current, accumulated energy, fan RPM, and per-GT energy where the backing MMIO registers exist.

## Important APIs and Data Structures
`struct i915_hwmon` owns shared register metadata, scale shifts, the root package `hwm_drvdata`, per-GT `hwm_drvdata`, and `hwmon_lock`. `struct hwm_reg` records the selected MMIO registers. `struct hwm_energy_info` and `struct hwm_fan_info` keep previous counter samples for overflow-aware energy and delta-based fan calculations. Public entry points are `i915_hwmon_register()`, `i915_hwmon_unregister()`, `i915_hwmon_power_max_disable()`, and `i915_hwmon_power_max_restore()`.

## Control Flow
Registration is limited to `IS_DGFX()` devices. `i915_hwmon_register()` allocates state, initializes package and GT driver data, calls `hwm_get_preregistration_info()` to choose valid registers and unit shifts, then registers the package hwmon device and optional per-GT devices. hwmon callbacks dispatch through `hwm_is_visible()`, `hwm_read()`, and `hwm_write()` into sensor-specific helpers. Reads take runtime-PM wakerefs around MMIO access. Power-limit writes serialize with GuC reset power-limit disable/restore through `reset_in_progress`, a waitqueue, and `hwmon_lock`.

## Dependencies
The file depends on Linux hwmon/sysfs APIs, jiffies, i915 runtime PM, `intel_uncore` MMIO helpers, pcode mailbox helpers, GT iteration, package power register definitions, and platform predicates such as `IS_DG1()`, `IS_DG2()`, and `IS_DGFX()`.

## Integration Points
It stores its state in `drm_i915_private->hwmon`. GuC reset or similar flows can call the power-limit disable/restore APIs. Userspace observes the resulting sensors under hwmon sysfs. Per-GT energy uses each GT's uncore and shares the root scale/unit configuration.

## Risks
Energy and fan counters are sampled deltas, so lock ordering and initial samples matter. The energy overflow correction assumes a single wrap between reads. Power-limit writes can block on reset completion and return `-EINTR`. Visibility checks perform pcode reads, which may fail or be unsupported on DG1/DG2 for I1. Incorrect register validity would expose unusable sysfs attributes.

## Test/Build Signals
Build depends on `CONFIG_HWMON`; the header provides stubs otherwise. Useful validation signals are successful i915 probe on dGfx, presence of expected hwmon sysfs files, sane sensor values, power-limit write/read round trips, and suspend/reset tests proving waitqueue wakeups and runtime-PM-protected MMIO remain safe.
