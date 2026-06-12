# Research: sources/linux/drivers/thermal/airoha_thermal.c

## Purpose

This file implements the Airoha EN7581 thermal sensor driver. It configures the SoC thermal monitor and SCU ADC path, reads and calibrates ADC samples into millidegrees Celsius, registers a device-tree thermal zone, programs low/high trip interrupts, and reports thermal events.

## Important APIs/data structures

- `struct airoha_thermal_priv` stores MMIO base, SCU regmap, SCU ADC resource, thermal zone pointer, and calibration values.
- `TEMP_TO_RAW()` and `RAW_TO_TEMP()` convert between millidegree temperatures and ADC raw values using calibration slope/offset/init temperature.
- `airoha_thermal_get_temp()` reads multiple ADC samples, drops min/max, averages the rest, and reports temperature.
- `airoha_thermal_set_trips()` programs high/low offset threshold registers and enables monitor sensing.
- `airoha_thermal_irq()` handles threshold interrupts and calls `thermal_zone_device_update()`.
- `airoha_thermal_probe()` maps resources, locates the SCU syscon, requests IRQ, initializes monitor/ADC/calibration, registers the thermal zone, and enables interrupts.

## Control flow

Probe allocates private state, maps the thermal monitor registers, obtains the `airoha,chip-scu` phandle and regmap, records the SCU ADC resource, requests a threaded IRQ, configures monitor sampling and ADC addressing, initializes ADC mode and calibration, registers thermal zone 0 with OF thermal data, stores driver data, and enables high/low offset interrupts. Temperature reads sample the ADC six times, remove the extreme values, and convert the average raw value. Trip programming clamps requested low/high values to representable raw range and writes threshold offsets before enabling sensor 0 monitoring.

## Dependencies

The driver depends on platform device resources, OF, `MFD_SYSCON` regmap access to the chip SCU, MMIO accessors, thermal OF zone registration, interrupts, bitfield helpers, and calibration values read from EN7581 spare/efuse registers.

## Integration points

Kconfig symbol `AIROHA_THERMAL` and the thermal Makefile build this driver. Device tree matching uses compatible `"airoha,en7581-thermal"` and requires an `airoha,chip-scu` phandle plus an IRQ and MMIO resource. The Linux thermal framework calls `get_temp` and `set_trips`; IRQ handling notifies the framework of violated or unspecified events.

## Risks

Several register bits are documented as swapped relative to hardware behavior; the code captures this with comments, so future edits should preserve the empirically correct mapping. `airoha_thermal_set_trips()` appears to clamp the low trip using `high` instead of `low`, which should be reviewed because it can program an unexpected low threshold. The monitor setup writes `EN7581_FILT_INTERVAL` twice in one register expression, likely intending one field to be `EN7581_SEN_INTERVAL`; this should also be checked. Calibration fallback uses the current ADC reading as offset and may be less accurate.

## Test/build signals

Build with `CONFIG_AIROHA_THERMAL` and syscon/OF dependencies. Runtime signals include thermal zone registration, plausible temperatures from repeated reads, trip programming through the thermal core, high/low IRQ delivery, and correct cleanup via devm resources. Hardware validation should compare raw ADC, converted temperature, efuse-calibrated paths, non-calibrated fallback, and interrupt thresholds.
