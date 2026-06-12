# Research: sources/linux/drivers/gpu/drm/xe/xe_hwmon.c

## Purpose
`xe_hwmon.c` registers the Xe discrete-GPU hardware monitoring device and implements sysfs-visible hwmon sensors for temperature, power limits, current limits, voltage, energy, and fan speed. It adapts several hardware access paths, including direct MMIO registers, pcode mailbox commands, PMT telemetry, and fan-control pcode commands, into the Linux hwmon callback model.

## Important APIs/Data Structures
The main internal state is `struct xe_hwmon`, which stores the `xe_device`, hwmon registration handle, serialization lock, unit scaling shifts, boot power limits, accumulated energy state, fan sample cache, and thermal limit/sensor data. Important helper structures are `struct xe_hwmon_energy_info`, `struct xe_hwmon_fan_info`, and `struct xe_hwmon_thermal_info`.

The external API is `xe_hwmon_register(struct xe_device *xe)`. The file also defines the `hwmon_ops` callbacks `xe_hwmon_is_visible`, `xe_hwmon_read`, `xe_hwmon_write`, and `xe_hwmon_read_label`, plus custom attributes for `power*_max_interval` and `power*_cap_interval`.

## Control Flow
Registration exits early for non-dGfx devices and SR-IOV VFs. Otherwise it allocates `struct xe_hwmon`, initializes a mutex, stores it in `xe->hwmon`, calls `xe_hwmon_get_preregistration_info()`, and registers a hwmon device via `devm_hwmon_device_register_with_info()`.

Pre-registration probes platform capabilities, initializes power scaling, reads boot power limits when mailbox power limits are available, seeds energy counters to avoid first-read spikes, seeds fan samples, and reads thermal limits if mailbox thermal info is supported. Runtime hwmon reads acquire runtime PM protection through `guard(xe_pm_runtime)`, dispatch by sensor type, and then perform MMIO, pcode, or PMT reads. Writes are limited to power/current attributes and use `hwmon_lock` around shared power-limit state.

## Dependencies
This file depends on Linux hwmon/sysfs, jiffies, units helpers, and DRM managed allocation. Xe dependencies include `xe_device`, `xe_mmio`, `xe_pcode`, `xe_pcode_api`, `xe_pm`, `xe_sriov`, `xe_vsec`, and register definitions for GT, MCHBAR, pcode, and PMT telemetry. It imports the `INTEL_PMT_TELEMETRY` namespace.

## Integration Points
The main integration point is driver initialization calling `xe_hwmon_register()`. The hwmon core calls back into this file to determine attribute visibility, read sensor values, write power/current limits, and provide labels. Platform feature flags in `xe->info` decide whether values come from mailbox power limits, legacy RAPL-style MMIO registers, Battlemage PMT telemetry, or pcode fan/thermal commands.

## Risks
Power-limit conversions use fixed-point fields and must avoid overflow or truncation; the code clamps user input to supported field ranges and boot firmware defaults. Energy counters are 32-bit hardware values, so accumulation must happen on every read to extend overflow duration. Visibility checks sometimes read hardware and can have side effects such as populating VRAM channel labels. Pcode failures may hide attributes or return zero, so firmware behavior affects user-visible hwmon layout.

## Test/Build Signals
Build coverage requires `CONFIG_HWMON` reachable and the Xe driver building with the referenced register and pcode definitions. Runtime signals include successful `devm_hwmon_device_register_with_info()`, visible `/sys/class/hwmon` entries on dGfx PF devices, debug messages indicating mailbox or register power-limit mode, and warnings on unsupported thermal, fan, PMT, or pcode operations.
