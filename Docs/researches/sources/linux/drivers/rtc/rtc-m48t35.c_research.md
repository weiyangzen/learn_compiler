# Research: sources/linux/drivers/rtc/rtc-m48t35.c

## Purpose
This file implements the platform RTC driver for SGS-Thomson M48T35 Timekeeper RAM chips. It provides time read/write support for a memory-mapped RTC register layout.

## Important APIs and Data Structures
`struct m48t35_rtc` models the chip's register layout at the end of the mapped region, with an alternate field order for `CONFIG_SGI_IP27`. `struct m48t35_priv` stores the RTC device, mapped register pointer, resource size/base, and spinlock. `m48t35_ops` provides read and set time operations.

## Control Flow
Probe obtains the memory resource, reserves it, maps it, initializes the spinlock, stores driver data, and registers the RTC. Reads set the hardware READ bit under lock, fetch BCD fields, restore the control register, and convert the fields to Linux `rtc_time` conventions. Writes validate the year range, convert fields to BCD, set the hardware SET bit under lock, write all calendar fields, and restore control.

## Dependencies
The driver depends on platform memory resources, MMIO byte accessors, RTC core, BCD helpers, spinlocks, and optional SGI IP27 layout selection.

## Integration Points
It binds as platform driver `rtc-m48t35` and exposes alias `platform:rtc-m48t35`. It is intentionally narrow: no IRQ, alarm, NVMEM provider, or OF table is defined here.

## Risks
The register struct assumes the RTC registers are located at offset `0x7ff8` within the mapped resource, so resource sizing and chip variant must match. Year handling supports 1970 through 2069 by rejecting values that cannot be represented safely. The RTC day-of-week register is ignored because the driver notes it is only updated by hardware when initially nonzero.

## Test and Build Signals
Build needs platform RTC and MMIO support. Runtime validation should include correct memory resource mapping, read/write BCD round-trips, SGI IP27 layout if configured, and rejection of unsupported years.
