# Research: sources/linux/drivers/thermal/renesas/rzg2l_thermal.c

## Purpose
Implements the Renesas RZ/G2L TSU thermal sensor driver. It starts the TSU, reads hardware or fallback calibration values, averages repeated ADC samples, applies curvature correction and calibration math, registers one OF thermal zone, and exposes hwmon sysfs.

## Important APIs/data structures
- `struct rzg2l_thermal_priv` stores device, MMIO base, thermal zone, reset control, and two calibration values.
- Register helpers `rzg2l_thermal_read()` and `rzg2l_thermal_write()`.
- Thermal op `rzg2l_thermal_get_temp()`.
- Hardware setup helper `rzg2l_thermal_init()`.
- Cleanup helpers `rzg2l_thermal_reset_assert_pm_disable_put()` and `rzg2l_thermal_remove()`.

## Control flow
- Probe allocates private data, maps TSU registers, obtains/deasserts reset, enables runtime PM, reads `OTPTSUTRIM_REG(0/1)` calibration values or defaults, initializes hardware, registers thermal zone ID 0, adds hwmon sysfs, and stores driver data.
- Initialization programs normal sensor/ADC mode, waits for hardware to enter normal operation, starts conversions, and polls `TSU_SS` for conversion-running state.
- Temperature reads take eight consecutive `TSU_SAD` samples with short sleeps, average them, apply integer-scaled curvature correction, then compute junction temperature from calibration points and round to 500 mC granularity.
- Remove unregisters hwmon sysfs, disables runtime PM, and asserts reset.

## Dependencies
- Linux thermal OF, hwmon helper, MMIO, polling helpers, reset framework, runtime PM, platform resources, and units/math helpers.
- Device tree compatible: `renesas,rzg2l-tsu`.

## Integration points
- Registers a single thermal zone with `.get_temp`.
- Adds hwmon attributes via `thermal_add_hwmon_sysfs()`.
- Uses reset and runtime PM to coordinate TSU lifecycle with the platform power domain.

## Risks
- If fuse calibration enable bits are missing, software defaults are used, reducing accuracy.
- Temperature math divides by `calib0 - calib1`; bad equal calibration values are not explicitly rejected.
- Probe uses `pm_runtime_get_sync()` without checking its return.
- No interrupt/trip programming is provided; thermal behavior depends on polling.

## Test/build signals
- Build is controlled by `CONFIG_RZG2L_THERMAL`.
- Probe debug reports whether hardware or software calibration values were used.
- Runtime validation includes successful TSU start, thermal-zone registration, hwmon sysfs, and plausible rounded temperatures.
