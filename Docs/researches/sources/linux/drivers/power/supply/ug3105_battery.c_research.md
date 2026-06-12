# Research: sources/linux/drivers/power/supply/ug3105_battery.c

## Purpose
This I2C driver exposes a uPI uG3105 battery monitor as an ADC-backed battery supply. It reports voltage and current through `adc-battery-helper` rather than using the chip's coulomb counter.

## Important APIs and Data Structures
- `struct ug3105_chip` embeds `struct adc_battery_helper` as its first member, and stores the I2C client, power supply, and ADC scale factors.
- `ug3105_psy_desc` delegates property handling to `adc_battery_helper_get_property()` and external-power handling to `adc_battery_helper_external_power_changed()`.
- `ug3105_get_voltage_and_current_now()` is the helper callback that reads battery voltage/current registers and applies scale factors.
- PM ops stop the monitor on suspend and restart it on resume.

## Control Flow
Probe allocates state, starts the chip in run mode and resets the coulomb counter, reads optional sense-resistor property `upisemi,rsns-microohm`, calculates voltage/current scaling, registers the battery power supply, initializes the ADC battery helper, and stores client data. Suspend stops helper polling then puts the chip in standby. Resume restarts the chip and resumes the helper. Remove and shutdown call `ug3105_stop()`.

## Dependencies
The driver depends on I2C SMBus word/byte operations, `adc-battery-helper.h`, power-supply registration, device properties, and simple PM ops.

## Integration Points
It binds to I2C ID `ug3105` and publishes supply name `ug3105_battery`. Battery characteristics and user-visible properties come through the shared ADC battery helper rather than local property arrays.

## Risks
The coulomb counter is deliberately unused because it can wrap while Linux is suspended or off, so capacity estimates are limited to helper behavior. `ug3105_start()` and `ug3105_stop()` ignore SMBus write errors. Current scaling depends on a correct sense-resistor property; the default is 10000 micro-ohms.

## Test and Build Signals
Build requires the ADC battery helper and I2C/power-supply APIs. Runtime validation should cover SMBus read failure handling, voltage/current scaling with default and custom sense resistor values, suspend/resume stop-start behavior, and clean shutdown.
