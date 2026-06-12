# Research: sources/linux/drivers/rtc/rtc-pic32.c

## Purpose
This platform driver supports the Microchip PIC32 RTC hardware. It provides memory-mapped BCD timekeeping, alarm IRQ support, periodic alarm configuration, clock gating around register access, and device wakeup support.

## Important APIs/data structures
`struct pic32_rtc_dev` stores the RTC device, MMIO base, clock, alarm lock, alarm IRQ, and a flag tracking whether the clock is kept enabled for alarm operation. `pic32_rtcops` provides time, alarm, proc, and alarm IRQ enable operations. Register offsets use PIC32 set/clear aliases from platform data helpers.

## Control flow
Probe allocates private data, gets the alarm IRQ, maps MMIO, acquires the RTC clock, allocates the RTC, enables and prepares the clock, enables the hardware through syskey unlock and control bits, initializes wakeup, registers the RTC, configures alarm frequency, requests the alarm IRQ, and finally disables the clock while leaving runtime alarm state tracked. Time reads enable the clock, sample fields, retry once if seconds are zero during an update window, decode BCD, and disable the clock. Time sets write BCD fields with the clock enabled. Alarm enable toggles the alarm bit and keeps the clock enabled while alarms are armed.

## Dependencies
The driver depends on platform devices, OF matching, MMIO I/O helpers, the clock framework, RTC core, BCD helpers, PIC32 platform syskey helpers, spinlocks, and IRQ handling.

## Integration points
The OF compatible is `microchip,pic32mzda-rtc`. The RTC core receives time/alarm/proc callbacks and range 2000-2099. The system wakeup path is enabled at probe. The platform clock must remain available for every register access and for active alarm operation.

## Risks
Alarm setting currently clears alarm time/date registers and toggles enable, so alarm time programming is limited or incomplete relative to the read_alarm fields. Clock enable/disable nesting is manual; incorrect changes could access registers with the clock off or leak clock enables. Reads retry only when seconds equals zero, which is a hardware-specific coherence heuristic. Remove disables alarm and unprepares the clock.

## Test/build signals
Build signals include platform, OF, clock, RTC, and PIC32 platform data support. Runtime signals include successful MMIO mapping, clock acquisition, RTC enablement, readable BCD time, IRQ delivery through `pic32_rtc_alarmirq()`, proc output for periodic IRQ state, and wake-capable suspend behavior.
