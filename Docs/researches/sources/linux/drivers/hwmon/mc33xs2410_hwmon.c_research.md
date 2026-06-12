# Research: sources/linux/drivers/hwmon/mc33xs2410_hwmon.c

## Purpose
`mc33xs2410_hwmon.c` is an auxiliary-bus hwmon driver for the NXP MC33XS2410 high-side switch family. It exposes central die temperature and four channel temperatures, plus channel over-temperature warning alarms and a writable warning threshold.

## Important APIs/Data Structures
- `mc33xs2410_hwmon_info` declares five temp channels: channel 0 die input only, channels 1-4 input/max/alarm.
- `mc33xs2410_hwmon_read()` reads diagnostic or control registers using MC33XS2410 helper APIs.
- `mc33xs2410_hwmon_write()` writes the common temperature warning threshold via `mc33xs2410_modify_reg()`.
- `mc33xs2410_temp_label` supplies human-readable channel labels.
- The auxiliary driver binds to `pwm_mc33xs2410.hwmon`.

## Control Flow
Probe derives the parent `spi_device` from the auxiliary device parent and registers hwmon with the SPI device as drvdata. Reads select die or per-channel temperature registers, convert 0.25 degree C LSB values with a -40 C offset, and read over-temperature warning state for channel alarms. Writes clamp `temp*_max` to -40 C through 215 C and update the 1 degree C threshold field.

## Dependencies
The driver depends on auxiliary bus, SPI device context from the parent, hwmon, and MC33XS2410 exported register helpers from `<linux/mc33xs2410.h>`.

## Integration Points
This driver is a functional child of a broader MC33XS2410 driver and does not own bus communication directly. All hardware access is delegated to parent helper functions for control, diagnostic, and modify operations.

## Risks
`mc33xs2410_hwmon_is_visible()` returns `temp_alarm` visible for channel 0 even though the channel table does not declare alarm for channel 0; core behavior should prevent invalid access, but the callback itself does not check channel. Alarm reads call `MC33XS2410_OUT_STA(channel)`, whose macro expects channels 1-4. The max threshold appears common across channels, so writing any channel's max changes the same register.

## Test/Build Signals
Build requires auxiliary bus, parent MC33XS2410 support, SPI, and hwmon. Runtime tests should validate labels, die/channel conversion, max threshold writes, alarm reads only for channels 1-4, and behavior when parent register helpers return errors.
