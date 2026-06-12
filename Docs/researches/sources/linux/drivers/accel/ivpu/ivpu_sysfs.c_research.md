# Research: sources/linux/drivers/accel/ivpu/ivpu_sysfs.c

## Purpose
`ivpu_sysfs.c` exposes a small readonly sysfs surface for device utilization, scheduling mode, and frequency reporting.

## Important APIs/data structures
- Sysfs show handlers: `npu_busy_time_us_show()`, `npu_memory_utilization_show()`, `sched_mode_show()`, `npu_max_frequency_mhz_show()`, `npu_current_frequency_mhz_show()`.
- `ivpu_dev_attrs[]` and `ivpu_dev_attr_group` define the exported attribute group.
- `ivpu_sysfs_init()` registers the group with `devm_device_add_group()`.

## Control flow
- `npu_busy_time_us_show()` accumulates completed busy time plus the currently active interval while jobs remain in `submitted_jobs_xa`.
- `npu_memory_utilization_show()` scans the BO list and sums sizes of resident BOs.
- `sched_mode_show()` maps firmware scheduling mode to `"HW"` or `"OS"`.
- Frequency handlers read max/current DPU frequency from hardware helpers; current frequency only probes hardware if runtime PM says the device is active.
- Initialization is one-shot at device setup time and logs only if sysfs group creation fails.

## Dependencies
- Device state from `ivpu_drv.h`.
- BO residency helpers from `ivpu_gem.h`.
- Firmware scheduling mode from `ivpu_fw.h`.
- Frequency helpers from `ivpu_hw.h`.
- Runtime-PM helper `pm_runtime_get_if_active()`.

## Integration points
- User space can poll these sysfs nodes for coarse telemetry without using IOCTLs.
- Busy-time accounting depends directly on job submission/completion logic in `ivpu_job.c`.
- Memory-utilization reporting depends on BO lifecycle tracking elsewhere in the driver.

## Risks
- Busy-time polling takes `submitted_jobs_lock`; frequent reads can perturb hot submission paths, which the file’s own documentation warns about.
- Memory utilization is resident-BO-based and not necessarily identical to user-visible allocation size or firmware-visible usage.
- Current frequency returns `0` for suspended devices, which callers must interpret as “inactive,” not necessarily “hardware supports 0 MHz.”

## Test/build signals
- Build signal: this file depends on BO tracking, firmware state, and HW frequency helpers all being available.
- Runtime signals are the presence and readability of the five attributes and sensible changes during workload, suspend, and idle transitions.
