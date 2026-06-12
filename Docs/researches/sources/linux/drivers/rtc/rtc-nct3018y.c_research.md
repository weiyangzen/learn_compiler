# Research: sources/linux/drivers/rtc/rtc-nct3018y.c

## Purpose
This driver supports the Nuvoton NCT3018Y I2C RTC. It exposes time, hour/minute/second alarm, voltage-low reporting, and optionally a common-clock `clkout`.

## Important APIs/Data Structures
- `struct nct3018y` stores the RTC device, I2C client, part number, and optional `clk_hw`.
- Register/bit macros define time, alarm, control, status, clock-output, and part-number fields.
- `nct3018y_rtc_ops` provides time, alarm, alarm IRQ enable, and ioctl operations.
- Optional `nct3018y_clkout_ops` exposes clock output rate, enable, and rate selection.

## Control Flow
Probe verifies I2C functionality, allocates state, marks wakeup capable, reads control and part registers, applies part-specific control setup, clears status, allocates the RTC, requests a falling-edge threaded IRQ when available, clears alarm/update features when no IRQ exists, optionally registers `clkout`, and registers the RTC. Time read checks status for valid battery/data state, then bulk reads time registers and decodes BCD fields. Time set may temporarily set the `TWO` bit for NCT3018Y parts, writes second/minute/hour and day/month/year fields, then restores control state. Alarm set writes second/minute/hour alarm registers and updates alarm mode. IRQ handling reads alarm enable/flag, reports `RTC_AF`, and disables alarm mode.

## Dependencies
The driver depends on I2C SMBus byte/block operations, RTC APIs, optional common clock framework, OF/I2C IDs, and user-copy support for `RTC_VL_READ`.

## Integration Points
Compatible string and I2C ID are both `nuvoton,nct3018y`/`nct3018y`. The RTC range is 2000-2099. `RTC_VL_READ` reports invalid data if battery status bits are absent. `clock-output-names` may rename the registered clock.

## Risks
Alarm support is only second/minute/hour, not full date. Status handling treats a zero status byte as invalid voltage/data. Several write paths return generic `-EIO` instead of preserving SMBus error codes. `of_clk_add_provider()` is not paired with explicit removal in this file.

## Test/Build Signals
Build with I2C, RTC, and optionally COMMON_CLK. Runtime checks should include SMBus functionality gating, status/voltage ioctl, time set/read, IRQ and no-IRQ feature behavior, alarm firing, and `clkout` rates of 32768, 1024, 32, and 1 Hz.
