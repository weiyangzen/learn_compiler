# Research: sources/linux/drivers/rtc/rtc-digicolor.c

## Purpose
`rtc-digicolor.c` implements RTC support for the Conexant Digicolor RTC block. It uses a reference register plus free-running time counter, supports alarm interrupts, and exposes simple RTC class operations.

## Important APIs/Data Structures
`struct dc_rtc` stores the RTC device and MMIO base. Command sequencing is handled by `dc_rtc_cmds()`, which writes `CMD_READ`, `CMD_WRITE`, `CMD_RESET`, or `CMD_NOP` and polls `DC_RTC_GO_BUSY`. `dc_rtc_ops` implements time, alarm, and alarm IRQ enable callbacks.

## Control Flow
Probe maps MMIO, allocates an RTC, obtains and requests the IRQ, stores driver data, assigns ops and `range_max = U32_MAX`, then registers the RTC. Time reads issue a read command sequence, read the reference value and a stable time counter value by double-sampling, add them, and convert to `rtc_time`. Time writes store a new reference and issue write/reset commands. Alarm reads combine reference plus alarm offset, check pending by comparing to current time, and report interrupt enable state. Alarm writes program `alarm_time - reference` and the interrupt enable bit.

## Dependencies
The driver depends on platform MMIO, `readb_relaxed_poll_timeout()`, RTC core, IRQs, OF compatible `cnxt,cx92755-rtc`, and relaxed I/O helpers.

## Integration Points
It registers platform driver `digicolor_rtc` through `module_platform_driver_probe()`. Userspace sees a standard RTC; hardware alarm interrupts are acknowledged by writing `DC_RTC_INTFLAG_CLEAR`.

## Risks
Command polling timeout is long and hardware-dependent. Alarm pending calculation appears inverted relative to usual "already fired" semantics because it sets pending when alarm time is greater than now. Alarm offsets can underflow if an alarm before the reference is programmed. Register accesses after probe do not validate every read/write operation.

## Test/Build Signals
Build requires platform, OF, IRQ, I/O polling, and RTC support. Runtime signals include successful command completion, stable double-read behavior, time set/read round trips, alarm interrupt clearing, interrupt enable state reflection, and no command timeout errors under load.
