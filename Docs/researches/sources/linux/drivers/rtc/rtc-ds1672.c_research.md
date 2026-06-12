# Research: sources/linux/drivers/rtc/rtc-ds1672.c

## Purpose
This file implements an I2C RTC driver for the Dallas/Maxim DS1672 timekeeper. The device stores time as a 32-bit seconds counter from the Unix epoch rather than discrete BCD calendar fields.

## Important APIs and Data Structures
- `ds1672_rtc_ops` provides `.read_time` and `.set_time`.
- `ds1672_read_time()` reads the control register first to verify the oscillator is enabled, then reads four counter bytes.
- `ds1672_set_time()` writes the four little-endian counter bytes and clears the control register to enable counting.
- The I2C and OF match tables identify `"ds1672"` and `"dallas,ds1672"`.

## Control Flow
Probe checks full I2C functionality, allocates an RTC device, sets `range_max` to `U32_MAX`, registers it, and stores the RTC in client data. Reads use a two-message I2C transfer to read control register 4; if `DS1672_REG_CONTROL_EOSC` is set, the driver warns and returns `-EINVAL`. It then reads counter bytes 0 through 3 and converts the unsigned seconds value with `rtc_time64_to_tm()`. Setting time converts `rtc_time` to seconds and writes six bytes: register pointer, four counter bytes, and a zero control register.

## Dependencies
The driver depends on Linux I2C core, RTC core, module infrastructure, and standard time conversion helpers. It does not use regmap, nvmem, alarms, or IRQs.

## Integration Points
The driver is an `i2c_driver` named `rtc-ds1672`. Device tree can bind through `dallas,ds1672`. User space gets a simple RTC without alarm, periodic, update, or nvmem features.

## Risks
The 32-bit counter limits representable time to February 2106. An oscillator-disabled device cannot be read until time is set. The driver assumes a successful six-byte send fully programs both counter and control; partial transfer is treated as `-EIO`. There is no explicit validation of unsupported trickle-charge settings.

## Test/Build Signals
Build with the DS1672 RTC driver and an I2C adapter supporting `I2C_FUNC_I2C`. Runtime signals are successful probe, read failure with warning when EOSC is set, valid read after setting time, and `range_max` reflected as a 32-bit seconds limit.
