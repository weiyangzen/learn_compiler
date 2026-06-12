# Research: sources/linux/drivers/power/supply/intel_dc_ti_battery.c

## Purpose
This file implements a battery driver for the coulomb counter inside the Intel Dollar Cove TI PMIC. The PMIC is not treated as a full autonomous fuel gauge; the driver combines instantaneous VBAT IIO readings, short-window coulomb-counter current measurements, and the shared `adc-battery-helper` voltage-based capacity logic.

## Important APIs and Data Structures
`struct dc_ti_battery_chip` embeds `struct adc_battery_helper` as its first field, then stores the device, PMIC regmap, `"VBAT"` IIO channel, registered power supply, and coulomb-counter gain/offset calibration.

The power-supply descriptor delegates most behavior to `adc_battery_helper_get_property()` and `adc_battery_helper_external_power_changed()`. The driver supplies `dc_ti_battery_get_voltage_and_current_now()` as the helper's sampling callback.

Register constants cover coulomb-counter control, sample counters, accumulators, EEPROM bank selection, and calibration fields. `CC_ACC_TO_UA()` converts accumulator and sample count to microamps.

## Control Flow
`dc_ti_battery_probe()` first exits unless `acpi_quirk_skip_acpi_ac_and_battery()` says Linux should replace ACPI battery handling. It waits for a `monitored-battery` firmware reference, gets the PMIC regmap from the parent `intel_soc_pmic`, gets the `"VBAT"` IIO channel, optionally gets a `"charged"` GPIO, initializes PMIC coulomb-counter hardware, registers the power supply, and initializes the ADC battery helper.

`dc_ti_battery_hw_init()` calibrates the coulomb counter, reads PMIC version and EEPROM trim data, and stores gain/offset corrections when the trim revision is supported.

`dc_ti_battery_get_voltage_and_current_now()` enables the coulomb counter, reads VBAT, waits long enough for samples, reads accumulator/sample registers in the required latch order, disables counting, applies offset/gain corrections, and returns voltage/current to the helper.

## Dependencies
The driver depends on platform devices created under the Intel SoC PMIC MFD, regmap, IIO, optional GPIO, ACPI quirks, runtime PM helpers from `adc-battery-helper`, and firmware properties.

## Integration Points
It integrates with the power-supply subsystem through an ADC-helper-backed battery named `"intel_dc_ti_battery"`. It consumes `"monitored-battery"` firmware data and the `"VBAT"` IIO channel. Source-local registration uses `module_platform_driver(dc_ti_battery_driver)` and a platform alias.

## Risks
Register sequencing is timing-sensitive: accumulator latching depends on reading `CC_ACC0` first, and the code sleeps to ensure enough samples. Unsupported trim revisions intentionally produce uncalibrated current values. Probe defers when firmware references or IIO channels are not ready. The driver only operates on systems where ACPI battery handling is skipped.

## Test and Build Signals
Build signals visible in this source are `module_platform_driver()`, `MODULE_ALIAS("platform:" DEV_NAME)`, runtime PM ops, and module metadata. Runtime signals include successful helper initialization, no PMIC I/O errors during hardware init, valid voltage/current samples, and correct suspend/resume behavior through `adc_battery_helper_suspend()` and `adc_battery_helper_resume()`. No file-local unit tests exist.
