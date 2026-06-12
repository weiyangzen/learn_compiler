# Research: sources/linux/drivers/rtc/rtc-cadence.c

## Purpose
`rtc-cadence.c` implements the Cadence RTC controller driver. It supports calendar/time registers, date-limited alarms, wake-capable interrupts, and required peripheral/reference clock management.

## Important APIs/Data Structures
`struct cdns_rtc` contains the RTC device, peripheral and reference clocks, mapped registers, and IRQ number. Register fields are manipulated with `FIELD_PREP()`/`FIELD_GET()` macros for time and calendar words. `cdns_rtc_ops` provides read/set time, read/set alarm, and alarm IRQ enable operations.

## Control Flow
Probe maps registers, gets the IRQ, obtains and enables `pclk` and `ref_clk`, validates the reference clock rate as 1 Hz or 100 Hz, requests the IRQ, sets supported date range 1900-2999, configures 24-hour mode, keeps RTC values across resets, marks wake capability, and registers the RTC. Time reads stop the time/calendar counters, read time and calendar registers, decode BCD fields, then restart. Time and alarm writes stop or disable relevant paths, write encoded values, and retry up to three times until hardware valid-status bits are set. The IRQ handler reads the event flag register, which clears it, and reports `RTC_AF`.

## Dependencies
The file depends on platform MMIO, OF compatible `cdns,rtc-r109v3`, clocks, interrupts, bitfield helpers, BCD conversion, RTC core, and PM wake IRQ enable/disable hooks.

## Integration Points
The platform driver is named `cdns-rtc`. Consumers interact through the RTC class. Device-tree clock names `pclk` and `ref_clk` are hard requirements, and the IRQ can be enabled as a wake source through `device_may_wakeup()`.

## Risks
The reference clock rate check is strict; unsupported but functioning board clocks fail probe. Read paths temporarily disable time/calendar progression, so register sequencing must remain short and paired. Alarm support programs month/day/hour/min/sec matching but not year. Valid-status retry failure returns `-EIO`, so timing-sensitive hardware may need careful validation.

## Test/Build Signals
Build should include platform, clock, OF, PM, and RTC support. Runtime signals include successful clock enable, valid reference-rate log behavior, time set/read round trips, alarm IRQ delivery and clearing, wake IRQ enablement across suspend/resume, and date range enforcement up to year 2999.
