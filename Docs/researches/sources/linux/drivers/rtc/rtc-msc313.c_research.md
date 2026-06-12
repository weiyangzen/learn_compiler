# Research: sources/linux/drivers/rtc/rtc-msc313.c

## Purpose
This driver supports the RTC block found in MStar/SigmaStar ARMv7 SoCs. It exposes a 32-bit seconds counter and a single match alarm through the RTC framework.

## Important APIs/Data Structures
- `struct msc313_rtc` stores the RTC device and MMIO base.
- Register constants describe control, frequency control, load, match, status, and counter registers.
- `msc313_rtc_ops` provides time, alarm, and alarm IRQ enable operations.
- `msc313_rtc_interrupt()` handles alarm interrupt delivery.

## Control Flow
Probe maps the RTC resource, obtains an IRQ, allocates the RTC, requests the shared IRQ, enables the input clock, writes the clock rate into frequency-control registers, stores private data, and registers the RTC. Time reads first verify the counter is enabled, assert `READ_EN_BIT`, busy-wait for the latch to complete, read low/high counter halves, and convert seconds to `rtc_time`. Time writes load low/high seconds, assert `LOAD_EN_BIT`, wait for completion, then enable the counter. Alarm programming writes match low/high seconds and enables or masks the interrupt.

## Dependencies
The driver depends on a platform MMIO resource, one platform IRQ, an enabled clock, RTC core APIs, and OF compatible `mstar,msc313-rtc`.

## Integration Points
The RTC range is `U32_MAX`. The interrupt is registered as shared and reports `RTC_IRQF | RTC_AF`. The clock rate directly programs the RTC frequency control words.

## Risks
The read and load latch loops have no timeout, so faulty hardware could spin indefinitely. `platform_get_irq()` errors are collapsed to `-EINVAL` rather than returning the original error. The alarm is absolute seconds and shares the same 32-bit range as the counter. The driver does not expose wakeup initialization.

## Test/Build Signals
Build validation should cover the platform RTC driver and clock dependency. Runtime tests should check that probe fails cleanly without an input clock, the counter starts after setting time, alarm IRQs clear and report once, and read/set operations do not hang under normal hardware behavior.
