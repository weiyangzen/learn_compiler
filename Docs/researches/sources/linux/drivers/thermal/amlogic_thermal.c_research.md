# Research: sources/linux/drivers/thermal/amlogic_thermal.c

## Purpose

This file implements the Amlogic thermal sensor driver for supported Meson/G12/A1 thermal sensors. It reads fused calibration data, enables the sensor clock and analog blocks, converts sensor codes to millidegrees Celsius, registers a device-tree thermal zone, and supports suspend/resume.

## Important APIs/data structures

- `struct amlogic_thermal_soc_calib_data` stores calibration constants `A`, `B`, `m`, and `n`.
- `struct amlogic_thermal_data` describes efuse offset, calibration data, and regmap config for a compatible.
- `struct amlogic_thermal` stores platform device, data pointer, sensor regmap, secure AO syscon regmap, clock, thermal zone, and trim info.
- `amlogic_thermal_code_to_millicelsius()` applies the documented calibration formula.
- `amlogic_thermal_initialize()` reads and validates calibration trim data.
- `amlogic_thermal_enable()` and `amlogic_thermal_disable()` control the clock and sensor enable bits.
- `amlogic_thermal_get_temp()` reads the sensor status register and reports a thermal framework temperature.

## Control flow

Probe allocates private data, gets match data, maps the sensor MMIO resource through a regmap, obtains the sensor clock, locates the secure AO syscon via `amlogic,ao-secure`, registers a thermal zone, adds hwmon sysfs attributes, reads and validates calibration trim, then enables the hardware. Temperature reads fetch `TSENSOR_STAT0`, mask the raw 16-bit code, and convert it using trim and SoC calibration constants. Remove and suspend disable the sensor; resume re-enables it.

## Dependencies

The driver depends on OF matching, platform MMIO resources, regmap MMIO, syscon regmap for secure AO efuse data, a clock provider, the thermal OF framework, and optional thermal hwmon helper. Its Kconfig restricts it to `OF && ARCH_MESON`.

## Integration points

The thermal Makefile builds this file under `CONFIG_AMLOGIC_THERMAL`. Device-tree compatibles select CPU or DDR calibration offsets for G12A and CPU offset for A1. The thermal framework calls the `get_temp` op; hwmon exposure is added through `devm_thermal_add_hwmon_sysfs()`.

## Risks

The driver rejects trim versions with no valid calibration bits, so systems with missing or incompatible efuse data will fail probe. The conversion uses signed trim handling and fixed-point divisions; changes need numerical validation against hardware documentation. Probe registers the thermal zone before calibration/enable, so an early read before initialization would rely on not being called until probe completes. `devm_thermal_add_hwmon_sysfs()` return value is ignored.

## Test/build signals

Build with `CONFIG_AMLOGIC_THERMAL` on Meson configurations. Runtime signals include successful syscon lookup, clock enable, thermal zone registration, valid calibration trim, plausible temperatures, hwmon node creation when enabled, and correct disable/enable across remove and suspend/resume. Negative tests should cover missing `amlogic,ao-secure`, invalid trim data, absent clock, and request length/status behavior from raw sensor reads.
