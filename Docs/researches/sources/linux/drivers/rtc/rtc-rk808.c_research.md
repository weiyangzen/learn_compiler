# Research: sources/linux/drivers/rtc/rtc-rk808.c

## Purpose
This platform driver supports RTC blocks in Rockchip RK808-series PMICs, including RK809/RK817 register layout differences. It provides BCD timekeeping, alarms, IRQ reporting, wake support, and conversion for a Rockchip calendar quirk where November has 31 days.

## Important APIs/data structures
`struct rk_rtc_compat_reg` abstracts control/status/alarm/time register addresses for RK808 versus RK817-like variants. `struct rk808_rtc` stores the parent regmap, RTC device, selected register map, and IRQ. `rk808_rtc_ops` provides time, alarm, and alarm IRQ enable operations. Calendar conversion helpers translate between Rockchip and Gregorian calendars using January 1, 2016 as an anchor.

## Control flow
Probe allocates private data, selects the register map based on parent PMIC variant, gets the parent regmap, starts the RTC and enables shadowed timer reads, clears status bits, enables wakeup, allocates the RTC, gets the platform IRQ, requests a threaded alarm IRQ, and registers the RTC. Time reads force a shadow update with GET_TIME, clear it to wait long enough, bulk-read time registers, decode BCD, and convert to Gregorian. Time sets convert to the Rockchip calendar, stop the RTC, bulk-write time registers, and restart. Alarm reads/writes use the alarm register block with the same calendar translation and toggle alarm interrupt bits.

## Dependencies
The driver depends on the RK808 MFD parent, parent regmap, platform bus, RTC core, BCD helpers, IRQ handling, and PM sleep wake IRQ helpers.

## Integration points
The platform alias is `rk808-rtc`. Parent PMIC variants `RK809_ID` and `RK817_ID` select RK817 registers; all others use RK808 registers. The RTC alarm interrupt is requested from platform IRQ 0. Suspend/resume toggles IRQ wake when the device may wake the system.

## Risks
The November 31 calendar workaround must be shared by firmware or other software that reads the same hardware. `gregorian_to_rockchip()` mutates the caller's `rtc_time`, including alarm input. Status clearing writes `RTC_STATUS_MASK`, so flag semantics must match hardware expectations. The IRQ handler returns the regmap error value cast as `irqreturn_t` on write failure, which is unusual.

## Test/build signals
Build coverage requires RK808 MFD headers, platform, regmap, RTC, and PM sleep support. Runtime signals include correct variant register selection, shadowed time read sequencing, Gregorian/Rockchip conversion around November/December, alarm IRQ status clearing, and wake IRQ enable/disable.
