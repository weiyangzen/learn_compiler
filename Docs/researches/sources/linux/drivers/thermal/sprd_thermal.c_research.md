# Research: sources/linux/drivers/thermal/sprd_thermal.c

## Purpose
Implements the Spreadtrum/Unisoc thermal controller driver. It reads efuse calibration, configures controller monitoring periods and overheat thresholds, registers per-child thermal zones, converts raw ADC data to milli-Celsius, enables hardware overheat signaling, and handles suspend/resume.

## Important APIs/data structures
- `struct sprd_thermal_sensor` stores per-sensor thermal zone, backpointer, device, calibration slope/offset, and ID.
- `struct sprd_thermal_data` stores variant data, sensors, clock, MMIO base, global ratio calibration, and sensor count.
- `struct sprd_thm_variant_data` stores ideal slope/intercept constants; this file defines `ums512_data`.
- Calibration helpers: `sprd_thm_cal_read()` and `sprd_thm_sensor_calibration()`.
- Conversion helpers: `sprd_thm_rawdata_to_temp()` and `sprd_thm_temp_to_rawdata()`.
- Hardware setup helpers: `sprd_thm_para_config()`, `sprd_thm_sensor_init()`, `sprd_thm_set_ready()`, and polling helpers.
- Thermal op `sprd_thm_read_temp()`.

## Control flow
- Probe selects variant match data, maps MMIO, counts child sensor nodes, enables the `enable` clock, configures monitoring periods/mode, reads global sign and ratio calibration cells, iterates child nodes to allocate sensors, parse `reg`, read per-sensor delta calibration, initialize thresholds and sensor enable bits, registers each OF thermal zone, marks hardware ready, waits for first temperature data, enables all zones, and stores driver data.
- Per-sensor calibration adjusts ideal slope and offset using efuse ratio and delta values.
- Temperature reads mask the sensor raw register and apply the calibrated linear formula.
- Hardware initialization programs hot and OTP raw thresholds, enables per-sensor overheat alarm bits, and enables each sensor.
- Suspend disables thermal zones, sensor bits, controller enable, and clock. Resume reenables the clock, sensors, ready state, interrupt clear/controller enable, waits for data, and reenables zones.
- Remove disables zones and explicitly unregisters devm thermal zones.

## Dependencies
- Linux thermal OF, platform/OF child nodes, nvmem cells, clocks, MMIO, polling helpers, and PM sleep ops.
- Device-tree compatible: `sprd,ums512-thermal`.
- Required nvmem cell names include global `thm_sign_cal`, `thm_ratio_cal`, and per-sensor `sen_delta_cal`.

## Integration points
- Registers one thermal zone per child sensor node ID.
- Enables hardware overheat interrupt signaling to PMIC even though the Linux driver does not request an IRQ handler.
- Uses variant data for SoC-specific ideal conversion constants.

## Risks
- Missing or malformed nvmem calibration aborts probe; there is no broad fallback in probe despite comments about defaults.
- Sensor count must be 1..8 and child `reg` IDs must align with the sensor array.
- No Linux IRQ handling is registered, so thermal framework updates rely on polling while hardware overheat signaling is autonomous.
- Conversion assumes a linear relationship and clamps raw/temp ranges.

## Test/build signals
- Build is controlled by the top-level Spreadtrum thermal Kconfig/Makefile entry.
- Probe failures identify missing match data, bad sensor count, clock failure, efuse calibration errors, and thermal-zone registration errors.
- Runtime validation includes first-temperature-ready polling success, enabled per-sensor zones, plausible calibrated temperatures, and suspend/resume restoring all zones.
