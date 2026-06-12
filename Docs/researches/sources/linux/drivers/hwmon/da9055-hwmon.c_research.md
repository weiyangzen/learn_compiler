# Research: sources/linux/drivers/hwmon/da9055-hwmon.c

## Purpose
This file implements the hwmon platform driver for the Dialog DA9055 PMIC. It exposes four voltage inputs (`VSYS`, `ADC IN1` through `ADC IN3`) and the PMIC junction temperature through sysfs attributes registered with `devm_hwmon_device_register_with_groups()`.

## Important APIs and Data Structures
- `struct da9055_hwmon` stores the parent MFD `struct da9055`, a general hwmon mutex, an IRQ/conversion mutex, and a completion used to wait for manual ADC conversions.
- `input_names[]` and `chan_mux[]` map hwmon channel indexes to labels and DA9055 ADC mux values.
- `da9055_adc_manual_read()` triggers a manual ADC conversion by writing `DA9055_REG_ADC_MAN`, waits for the `HWMON` IRQ completion, then combines high and low ADC result registers.
- `da9055_auto_ch_show()` enables continuous ADC mode for a voltage channel, waits briefly, reads the channel result register, disables continuous mode, and formats millivolts.
- `da9055_tjunc_show()` reads the manual temperature channel and calibration offset and converts the ADC code to Celsius.
- `SENSOR_DEVICE_ATTR_RO()` declarations define `in*_input`, `in*_label`, `temp1_input`, and `temp1_label`.

## Control Flow
Probe allocates `struct da9055_hwmon`, initializes mutexes and completion, retrieves the parent `struct da9055`, obtains the named platform IRQ `HWMON`, requests a threaded IRQ, and registers the hwmon attribute group. Voltage reads serialize through `hwmon_lock`, temporarily enable automatic conversion for the selected channel, then disable it before returning. Temperature reads call the manual conversion path, which serializes through `irq_lock`, arms conversion, waits up to 500 ms for the IRQ handler to complete the conversion, and reads result registers.

## Dependencies
The driver depends on the DA9055 MFD core and register definitions (`linux/mfd/da9055/core.h`, `linux/mfd/da9055/reg.h`), the platform bus, managed hwmon registration, sysfs sensor helpers, IRQ handling, mutexes, delays, and completions. Hardware access is through `da9055_reg_read()`, `da9055_reg_write()`, and `da9055_reg_update()` supplied by the parent MFD.

## Integration Points
The module registers as platform driver `da9055-hwmon` and declares `MODULE_ALIAS("platform:da9055-hwmon")`, so it is instantiated by the DA9055 MFD cell. Its hwmon device is named `da9055`, and userspace sees standard hwmon voltage and temperature files. The `HWMON` IRQ is an essential integration point because manual temperature conversion completion depends on it.

## Risks
- Manual ADC reads fail with `-ETIMEDOUT` if the IRQ is missing, misnamed, masked, or never delivered.
- `da9055_auto_ch_show()` has several error exits; failure to disable auto mode is best-effort and could leave channel conversion enabled if the disable write fails.
- Temperature conversion uses fixed-point constants and a trim register, so incorrect register definitions or trim data can skew readings.
- Voltage reads assume `DA9055_REG_VSYS_RES + channel` layout matches the channel enum.

## Test and Build Signals
Build coverage comes from compiling the hwmon driver with DA9055 MFD support. Runtime smoke tests should verify the platform device probes, the `HWMON` IRQ is requested, and all `in*_input`, `in*_label`, `temp1_input`, and `temp1_label` files read successfully. Error-path tests should cover missing IRQ, ADC timeout, and register read/write failures.
