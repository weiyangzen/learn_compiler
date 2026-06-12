# Research: sources/linux/drivers/cpuidle/sysfs.c

## Purpose
Implements the cpuidle sysfs interface: subsystem-wide governor/driver attributes plus per-CPU cpuidle directories, per-state statistics, and per-driver attributes.

## Important APIs/Data Structures
- Global attributes: `available_governors`, `current_driver`, `current_governor`.
- Kobject wrappers: `cpuidle_device_kobj`, `cpuidle_state_kobj`, `cpuidle_driver_kobj`.
- Device/state/driver helpers: `cpuidle_add_interface()`, `cpuidle_add_sysfs()`, `cpuidle_add_device_sysfs()`, `cpuidle_add_state_sysfs()`, `cpuidle_add_driver_sysfs()`, plus matching remove functions.
- State attributes include name/desc, usage counters, residency counters, disable control, and optional suspend-to-idle counters.

## Control Flow
At subsystem init, `cpuidle_add_interface()` creates the top-level cpuidle attribute group under the CPU bus root. Per device, `cpuidle_add_sysfs()` creates `/sys/devices/system/cpu/cpuX/cpuidle`, `cpuidle_add_device_sysfs()` populates per-state and per-driver child objects, and removal functions tear them down with completion-backed kobject lifetime management. Writes to `current_governor` trigger governor lookup/switching; writes to per-state `disable` update user-disable flags on the device.

## Dependencies
Depends on the cpuidle core device/driver/governor globals, kobject/sysfs infrastructure, CPU device objects, and optional suspend support for s2idle statistics.

## Integration Points
This file is called directly by `cpuidle.c` during device enable/disable and subsystem init. It exposes live cpuidle state to userspace and feeds userspace state-disable actions back into the cpuidle core.

## Risks
Sysfs lifetime is complex because state and driver kobjects outlive transient operations; the code uses completions to avoid use-after-free. Userspace can disable states, so selection bugs may come from policy changes outside driver code. Driver state ordering and counts must stay consistent with what sysfs creates.

## Test/Build Signals
Runtime evidence includes the presence of `cpuidle` directories under CPU devices, readable governor/driver attributes, and mutable state `disable` knobs. Builds differ when suspend support is enabled because extra s2idle attributes appear.
