# Research: sources/linux/drivers/rtc/rtc-spear.c

## Purpose
This file implements the ST SPEAr RTC driver. It provides BCD calendar time, alarm programming, interrupt delivery, clock management, shutdown cleanup, and suspend wake support.

## Important APIs and Data Structures
`struct spear_rtc_config` holds the RTC device, clock, spinlock, MMIO base, and a wake IRQ flag. Register macros describe time, date, alarm, control, and status registers, including busy and lost-write bits. `spear_rtc_ops` exposes full time and alarm operations.

## Control Flow
Probe allocates state and RTC device, obtains the alarm IRQ, requests the IRQ, maps MMIO, enables the clock, initializes locking, sets date range 0000-9999, registers the RTC, and enables wakeup. Reads wait for `STATUS_BUSY` to clear, then reread time until it changes consistently, decode packed BCD fields, and return. Writes convert `rtc_time` to packed BCD, wait for not-busy, write time/date or alarm registers, and check lost-write status. Alarm IRQ enable clears pending status and toggles `INT_ENABLE`. The IRQ handler checks `RTC_INT_MASK`, clears it, and reports `RTC_AF`. Suspend either enables IRQ wake or disables interrupt and clock; resume reverses the chosen path.

## Dependencies
Dependencies include MMIO platform resources, one IRQ, a required clock, spinlocks, delay helpers, RTC core, BCD helpers, and optional OF compatible `st,spear600-rtc`.

## Integration Points
It registers as platform driver `rtc-spear` with platform alias `rtc-spear`. The driver cooperates with system suspend through `device_may_wakeup()` and disables interrupts on shutdown.

## Risks
The helper functions mutate `struct rtc_time` in place during BCD conversion, so callers must not reuse those structures as binary after set paths. Busy waits are bounded by about 80 ms but ignore a hard timeout result. Lost-write bits are the main error signal for set operations. Alarm enable state is only a control bit, not a richer pending-state model.

## Test and Build Signals
Build with `CONFIG_RTC_DRV_SPEAR`, OF match coverage, and clock provider availability. Runtime tests should check time read/write round trips, alarm IRQ delivery, lost-write handling, suspend/resume with and without wakeup enabled, and clock disable during remove and shutdown.
