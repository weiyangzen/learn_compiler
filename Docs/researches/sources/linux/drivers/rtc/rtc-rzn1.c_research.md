# Research: sources/linux/drivers/rtc/rtc-rzn1.c

## Purpose
This file implements the Renesas RZ/N1 MMIO RTC driver. It supports timekeeping, alarms up to one week ahead, optional second-accurate alarm completion via a PPS interrupt, and offset calibration when using the standard 32.768 kHz mode.

## Important APIs and Data Structures
`struct rzn1_rtc` stores the RTC device, MMIO base, a spinlock protecting `CTL1`, and cached alarm time. Two RTC ops tables exist: `rzn1_rtc_ops_subu` includes offset callbacks, while `rzn1_rtc_ops_scmp` omits them when the driver uses SCMP for non-32768 Hz clocks.

## Control Flow
Probe maps registers, gets the alarm IRQ, allocates the RTC, enables runtime PM, optionally reads an `xtal` clock, disables the controller, selects SUBU or SCMP mode, enables the controller, disables interrupts, requests alarm and optional PPS IRQs, adjusts feature bits when PPS is missing, and registers the RTC. Time read rejects stopped counters, reads snapshot registers, and rereads if the seconds counter changed. Time set stops counting if needed, writes BCD time/calendar registers, and restarts. Alarm set enforces a one-week maximum, programs minute/hour/weekday registers, stores the full target time, and enables either minute alarm or 1-second IRQ follow-up.

## Dependencies
The driver depends on platform resources, MMIO accessors, clock framework, runtime PM, RTC helpers, spinlocks, IRQs, and polling helpers.

## Integration Points
`module_platform_driver(rzn1_rtc_driver)` registers the OF-matched `renesas,rzn1-rtc` platform driver. Runtime PM keeps the device active while registered. Alarm IRQ and optional PPS IRQ cooperate to emulate second-accurate alarms when the hardware alarm itself only matches minute/hour/weekday.

## Risks
The alarm calculation uses day-of-month delta to derive weekday, so month boundaries require careful validation. Returning inside `guard(spinlock_irqsave)` paths must preserve lock semantics as intended by the guard macro. If the `xtal` rate is not 32768 Hz, offset support is intentionally unavailable because SCMP consumes that function. Missing PPS downgrades alarm precision to minutes.

## Test and Build Signals
Runtime checks should cover probe with no xtal, 32768 Hz xtal, and non-32768 Hz xtal; time read while stopped; set-time stop/restart polling; alarms less than a minute away, more than a minute away, and out of one-week range; optional PPS absence; and offset read/write only in SUBU mode.
