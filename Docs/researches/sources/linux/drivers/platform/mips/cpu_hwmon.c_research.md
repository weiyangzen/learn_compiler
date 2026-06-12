# Research: sources/linux/drivers/platform/mips/cpu_hwmon.c

## Purpose
This driver exposes Loongson CPU package temperature sensors through the Linux hwmon sysfs interface and runs a periodic over-temperature guard. It supports both CSR-based temperature access and legacy `loongson_chiptemp` register access, normalizing chip-specific raw readings into millidegrees Celsius.

## Important APIs/Data Structures
- `loongson3_cpu_temp(int cpu)` is the exported local conversion helper used by the sysfs callbacks and thermal work.
- `SENSOR_DEVICE_ATTR(tempN_input/tempN_label, ...)` defines up to four hwmon package readings.
- `cpu_hwmon_group` and `cpu_hwmon_is_visible()` hide attributes beyond `nr_packages`.
- `thermal_work` is a deferrable delayed work item that checks temperatures every five seconds after the initial delay.
- `CPU_THERMAL_THRESHOLD` is fixed at `90000` millidegrees Celsius.

## Control Flow
Module init detects CSR temperature support with `cpu_has_csr()` and `LOONGSON_CSR_FEATURES`; otherwise it requires `loongson_chiptemp[0]`. It computes package count from `loongson_sysconf.nr_cpus / cores_per_package`, registers an hwmon device with grouped attributes, and schedules `do_thermal_timer()`. Temperature reads choose CSR or legacy chiptemp registers, then switch on PRID revision to apply the appropriate conversion. The delayed work loops over all packages and calls `orderly_poweroff(true)` when any package exceeds the threshold. Module exit cancels the work and unregisters the hwmon device.

## Dependencies
The file depends on Linux hwmon, sysfs sensor attributes, delayed work, reboot poweroff support, and Loongson-specific headers for CPU IDs, CSR registers, chip temperature addresses, and system configuration.

## Integration Points
The visible kernel interface is the hwmon device named `cpu_hwmon`, with `temp*_input` and `temp*_label` files. It integrates with the system power path through `orderly_poweroff(true)` and with Loongson platform setup through `loongson_sysconf` and temperature register definitions.

## Risks
The driver assumes package count fits the four statically declared sensor pairs. A bad `cores_per_package` value would affect visibility calculations. The poweroff threshold is hard-coded and independent of the kernel thermal framework. Revision-specific conversion errors could cause false readings, including premature shutdown or missed high temperature.

## Test/Build Signals
Build coverage requires the MIPS Loongson platform headers and hwmon support. Runtime signals include successful `hwmon_device_register_with_groups()`, expected `temp*_input` values under `/sys/class/hwmon`, and log messages from init or high-temperature shutdown paths.
