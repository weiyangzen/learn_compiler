# Research: sources/linux/drivers/rtc/rtc-moxart.c

## Purpose
This driver registers the MOXA ART RTC as a Linux RTC class device. The hardware is accessed through three GPIO lines rather than a normal memory, I2C, or SPI bus, so the driver implements a small bit-banged serial protocol for BCD time reads and writes.

## Important APIs/Data Structures
- `struct moxart_rtc` stores the RTC device, a spinlock, and GPIO descriptors for data, serial clock, and reset.
- `moxart_rtc_write_byte()`, `moxart_rtc_read_byte()`, `moxart_rtc_read_register()`, and `moxart_rtc_write_register()` implement the GPIO protocol.
- `moxart_rtc_ops` exposes only `.read_time` and `.set_time`.
- Register command constants such as `GPIO_RTC_SECONDS_R`, `GPIO_RTC_YEAR_W`, and `GPIO_RTC_PROTECT_W` define the command byte interface.

## Control Flow
Probe allocates private data, obtains the three named GPIOs (`rtc-data`, `rtc-sclk`, `rtc-reset`), initializes the spinlock, stores driver data, and registers the RTC. Time writes disable RTC write protection, write BCD year/month/day/hour/minute/second registers, then restore protection. Time reads serially fetch BCD fields, handle 12-hour and 24-hour encodings, compute weekday and yearday fields, and return the populated `rtc_time`.

## Dependencies
The driver depends on GPIO descriptor APIs, the RTC class, platform device binding, and OF matching for `moxa,moxart-rtc`. It uses `udelay()` for protocol timing, `local_irq_save()` around individual serial transfers, and a spinlock around full read/write transactions.

## Integration Points
The RTC framework sees this as a simple platform RTC with no alarm support. Device tree must provide the compatible string and the three GPIO lines. The RTC core calls the two class operations directly through `dev_get_drvdata()`.

## Risks
The bit-banged protocol is timing-sensitive and disables local interrupts during byte transactions. There is no timeout or validation around GPIO-level protocol completion. The year handling is limited to a two-digit BCD year rebased around 2000, and the leap-year calculation is simplified. Alarm, wake, and voltage-loss reporting are absent.

## Test/Build Signals
Build coverage comes from compiling the platform driver with GPIO and RTC support. Runtime smoke tests should confirm device-tree GPIO polarity, successful `hwclock -r`, `hwclock -w`, and stable reads across second rollover. Since no IRQs are registered, alarm tests should show no alarm capability.
