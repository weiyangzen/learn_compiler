# Research: sources/linux/drivers/rtc/rtc-pl031.c

## Purpose
This file implements the ARM AMBA PL031 RTC driver, including support for original ARM hardware and ST Microelectronics variants. It provides time, alarm, interrupt, wake IRQ, and variant-specific clockwatch/calendar format handling.

## Important APIs/data structures
`struct pl031_vendor_data` carries variant RTC ops, clockwatch flags, weekday quirks, IRQ flags, and supported time ranges. `struct pl031_local` stores the selected vendor data, RTC device, and MMIO base. The common `pl031_alarm_irq_enable()` controls alarm interrupt mask and clears pending alarms. ST v2 variants use packed calendar registers plus separate BCD year registers.

## Control flow
Probe requests AMBA regions, duplicates variant ops, maps MMIO, enables the base counter or ST clockwatch mode, fixes the ST reset weekday quirk when needed, initializes wake capability, allocates/registers the RTC, and requests the IRQ if present. ARM/ST v1 ops treat the data and match registers as seconds counters. ST v2 ops convert between Gregorian `rtc_time` and packed fields in DR/MR plus BCD years in YDR/YMR. The interrupt handler reads masked interrupt status, clears alarm interrupts, and reports `RTC_AF | RTC_IRQF`.

## Dependencies
The driver depends on AMBA bus matching, RTC core, MMIO, BCD helpers for ST v2, wake IRQ helpers, and interrupt handling. It uses variant data from the AMBA ID table instead of OF matching.

## Integration points
AMBA IDs bind the ARM PL031 and two ST variants. The RTC core consumes per-variant ops and range limits, including year 0-9999 for ST v2. PM wake integration uses `devm_device_init_wakeup()` and `devm_pm_set_wake_irq()`.

## Risks
ST v2 weekday fields must be valid or recalculated; invalid weekday input returns `-EINVAL`. ST variants require clockwatch enable and reset weekday correction. IRQ flags differ for ST v2 because the IRQ may be shared and conditionally suspended. Remove frees IRQ manually but uses devm mapping/RTC allocation, so manual and devm lifetimes are mixed.

## Test/build signals
Build coverage requires AMBA and RTC support. Runtime signals include binding all AMBA IDs, correct seconds-counter operation on ARM/ST v1, correct packed-date conversion on ST v2, alarm IRQ masking/unmasking, wake IRQ behavior, and range enforcement through RTC core registration.
