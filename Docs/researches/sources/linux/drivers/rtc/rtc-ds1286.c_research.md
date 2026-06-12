# Research: sources/linux/drivers/rtc/rtc-ds1286.c

## Purpose
`rtc-ds1286.c` implements RTC support for the Dallas DS1286 memory-mapped RTC. It provides time, alarm, optional watchdog interrupt ioctls, and procfs status reporting.

## Important APIs/Data Structures
`struct ds1286_priv` stores the RTC device, a `u32 __iomem` register array, and a spinlock. Accessors `ds1286_rtc_read()` and `ds1286_rtc_write()` read/write low bytes through raw 32-bit MMIO slots. `ds1286_ops` includes ioctl, proc, time, alarm, and alarm IRQ enable callbacks.

## Control Flow
Probe maps the platform resource, initializes the lock, stores private data, and registers the RTC. Time reads wait briefly if the transfer-enable bit indicates update activity, lock, set `RTC_TE`, read date/time registers, restore command state, unlock, convert BCD, and adjust the DS1286 year base. Time writes validate representable years, encode BCD, lock, set transfer-enable, write registers plus hundredths zero, restore command state, and unlock. Alarm IRQ enable toggles the time alarm mask bit; alarm set programs hour/minute only and requires seconds zero.

## Dependencies
The driver depends on platform MMIO, RTC core, `linux/rtc/ds1286.h` register definitions, BCD helpers, spinlocks, optional RTC dev ioctl support, and optional procfs support.

## Integration Points
It binds platform devices named `rtc-ds1286`. Proc output exposes oscillator, square-wave, alarm mode, watchdog alarm, interrupt mode, and pin mode state. RTC dev ioctls `RTC_WIE_ON/OFF` control watchdog interrupt masking when the dev interface is enabled.

## Risks
Year conversion is DS1286-specific and non-obvious, with valid set years derived from a 1940 offset. Alarm support is limited to minute/hour matching and does not set full date fields. The busy wait uses jiffies and `barrier()` rather than sleeping. Raw MMIO access assumes the platform maps registers as 32-bit spaced entries.

## Test/Build Signals
Build should cover RTC, platform, procfs, and RTC dev ioctl configurations. Runtime validation should include time round trips across year boundaries, alarm enable/mask behavior, proc status accuracy, watchdog ioctl behavior, and correct mapping of the platform register resource.
