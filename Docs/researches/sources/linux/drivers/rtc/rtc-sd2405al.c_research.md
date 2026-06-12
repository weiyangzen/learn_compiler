# Research: sources/linux/drivers/rtc/rtc-sd2405al.c

## Purpose
This file provides an I2C RTC driver for the SD2405AL chip. It supports reading and setting calendar time from BCD registers and does not expose alarm functionality.

## Important APIs and Data Structures
`struct sd2405al` stores the device and regmap. The register definitions cover time registers, control registers, write-enable bits, timer flag register, countdown register, and general RAM range. `sd2405al_rtc_ops` exposes `read_time` and `set_time`.

## Control Flow
Probe checks I2C functionality, creates an 8-bit regmap, allocates the RTC device, sets supported range to 2000-2099, stores driver data, and registers the RTC. Reading bulk-loads the seven time registers, masks BCD fields, converts 12-hour mode to 24-hour values when needed, and adds the 2000 epoch offset. Setting time converts fields to BCD, forces 24-hour mode, enables register writes through the required WRTC1/WRTC2/WRTC3 sequence, bulk-writes the time registers, clears the time flag register, disables writes in reverse order, and logs debug output.

## Dependencies
The driver depends on I2C transfers, regmap, RTC core helpers, BCD conversion, the I2C ID `sd2405al`, and OF compatible `dfrobot,sd2405al`.

## Integration Points
It registers as an I2C driver named `sd2405al`. Its primary integration is the RTC class device; the chip's general RAM is described in constants but not exported through nvmem here.

## Risks
The write-enable order is documented as important, so error paths between enabling and disabling writes can leave the device writable if a bulk write or flag clear fails. The year range is hard-limited to 2000-2099. Month and weekday encoding must remain aligned with Linux `struct rtc_time` conventions.

## Test and Build Signals
Build with I2C, regmap, and `CONFIG_RTC_DRV_SD2405AL`. Runtime checks should include 12-hour and 24-hour read conversion, set-time followed by read-back, failed-I2C error propagation, and boundary dates in 2000 and 2099.
