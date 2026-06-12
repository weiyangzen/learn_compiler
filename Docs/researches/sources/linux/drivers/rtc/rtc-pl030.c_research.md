# Research: sources/linux/drivers/rtc/rtc-pl030.c

## Purpose
This file implements a minimal ARM AMBA PL030 RTC driver. It exposes a 32-bit seconds counter and match register as RTC time and alarm through the generic RTC core.

## Important APIs/data structures
`struct pl030_rtc` stores the mapped register base. `pl030_ops` provides read/set time and read/set alarm. Register definitions cover data read, match, end-of-interrupt/status, load, and control registers.

## Control flow
Probe requests AMBA regions, allocates private data and RTC device, maps the MMIO resource, disables interrupts/control, clears pending interrupt state, stores driver data, requests the IRQ, and registers the RTC. Time reads convert the data register seconds value to `rtc_time`; time sets write the load register one second ahead because hardware transfers the load value on the next 1 Hz edge. Alarm reads and writes map directly to the match register. The IRQ handler only writes EOI and reports handled.

## Dependencies
The driver depends on AMBA bus support, RTC core, MMIO accessors, interrupt handling, and manual `ioremap`/`iounmap` region management.

## Integration points
AMBA ID `0x00041030` binds the driver. The RTC core sees a range up to `U32_MAX`. The IRQ line is requested during probe and freed at remove, but the driver does not call `rtc_update_irq()` for alarm notification.

## Risks
The interrupt handler clears the hardware interrupt but does not notify the RTC core, so alarm users may not receive RTC events. Set-time accuracy is limited by the documented one-second-ahead load behavior. Manual resource cleanup is mixed with devm allocation, so error paths and remove must keep mapping, IRQ, and AMBA regions balanced.

## Test/build signals
Build coverage requires AMBA and RTC support. Runtime signals include AMBA region acquisition, IRQ request success, RTC registration, counter read/write behavior with the one-second load adjustment, match register alarm programming, and no stale interrupt after EOI writes.
