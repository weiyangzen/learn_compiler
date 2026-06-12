# Research: sources/linux/drivers/rtc/rtc-xgene.c

## Purpose
This file implements the APM X-Gene SoC RTC driver. It provides a simple MMIO seconds-counter RTC with one alarm comparator, IRQ handling, clock management, and suspend/resume wake behavior.

## Important APIs/Data Structures
- Register macros define current counter value, match register, load register, control bits, status, raw status, end-of-interrupt, and version.
- `struct xgene_rtc_dev` stores the RTC device, MMIO base, clock, and saved IRQ wake/enable state.
- `xgene_rtc_ops` exposes time, alarm, and alarm IRQ callbacks.

## Control Flow
Probe allocates state, maps the CSR resource, allocates the RTC, requests the platform IRQ, obtains and enables the RTC clock, enables the RTC through `RTC_CCR_EN`, initializes wakeup, sets `range_max = U32_MAX`, and registers the RTC. Time reads convert `RTC_CCVR` seconds to `rtc_time`; time writes write seconds to `RTC_CLR` and read back as a barrier, with a hardware note that the visible counter updates after one second. Alarm writes store the match seconds in `RTC_CMR` and then enable or disable alarm IRQs. IRQ enable manipulates `RTC_CCR_IE` and `RTC_CCR_MASK`. The interrupt handler verifies `RTC_STAT_BIT`, reads `RTC_EOI` to clear, and reports an alarm event. Suspend either enables IRQ wake or disables the alarm and clock while saving whether the alarm was enabled; resume reverses that.

## Dependencies
The driver depends on platform MMIO resources, clk framework, IRQ registration, OF matching, RTC core, and PM operations.

## Integration Points
The platform driver name is `"xgene-rtc"` and the OF compatible is `"apm,xgene-rtc"`. The RTC is integrated with the system wakeup framework through `device_init_wakeup()` and `enable_irq_wake()`.

## Risks
`read_alarm()` returns time zero because the comment says CMR should be read if possible; userspace cannot inspect the programmed alarm time accurately through this callback. The seconds counter and alarm are 32-bit, limiting range to `U32_MAX`. Clock disable on non-wakeup suspend assumes the RTC state is either retained by hardware or restored sufficiently on resume. There is no offset/calibration support.

## Test/Build Signals
Build requires X-Gene platform dependencies, OF, clk, MMIO, and RTC support. Runtime signals include clock enable success, IRQ delivery and EOI clearing, set/read time behavior after the one-second update latency, alarm enable mask transitions, and suspend/resume wake path behavior.
