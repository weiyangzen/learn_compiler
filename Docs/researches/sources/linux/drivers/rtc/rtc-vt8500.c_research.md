# Research: sources/linux/drivers/rtc/rtc-vt8500.c

## Purpose
This file implements an MMIO RTC driver for VIA/WonderMedia VT8500-style SoCs. It exposes time, alarm, and alarm interrupt control through the Linux RTC class.

## Important APIs/Data Structures
- Register offset macros define the RTC's time, date, alarm, control, interrupt, calibration, and status registers.
- Bitfield macros define BCD-packed date/time layout, alarm match-enable bits, and control/status bits.
- `struct vt8500_rtc` stores the MMIO base, alarm IRQ, registered RTC device, and a spinlock used by the interrupt handler.
- `vt8500_rtc_ops` supplies `read_time`, `set_time`, `read_alarm`, `set_alarm`, and `alarm_irq_enable`.

## Control Flow
Probe allocates driver state, initializes the lock, gets the platform IRQ, maps the MMIO resource, enables the RTC in 24-hour mode, allocates the RTC device, sets the 2000-2199 supported range, requests the alarm IRQ, and registers the RTC. Reads fetch the date and time registers and decode packed BCD fields into `rtc_time`, including a century bit that maps into years 2000-2199. Time writes encode date and time fields into the set registers. Alarm reads decode the alarm register, derive enabled state from match bits, derive pending state from interrupt status, and validate the resulting time. Alarm writes encode day/hour/minute/second plus enable bits. The IRQ handler locks, reads and clears interrupt status, unlocks, and reports `RTC_AF | RTC_IRQF` when an alarm bit was set.

## Dependencies
The driver depends on platform-device resources, MMIO helpers (`devm_platform_ioremap_resource`, `readl`, `writel`), IRQ registration, BCD helpers, OF matching, and the RTC core.

## Integration Points
The OF compatible is `"via,vt8500-rtc"` and the platform driver name is `"vt8500-rtc"`. It integrates with the generic RTC alarm APIs but does not implement offset/calibration despite a calibration register definition.

## Risks
The alarm format lacks month/year fields, so full-date alarm semantics depend on how the RTC core and hardware interpret the partial date. Remove writes zero to `VT8500_RTC_IS`, with a comment saying "Disable alarm matching"; if hardware expects alarm disable through `VT8500_RTC_AS`, that cleanup may be incomplete. The interrupt handler calls `rtc_update_irq` even if no recognized event bit was set, with `events == 0`.

## Test/Build Signals
Build requires platform MMIO and OF RTC support. Runtime validation includes successful MMIO mapping, IRQ request, RTC registration, correct date range behavior across the century bit, alarm pending/enabled reporting, and interrupt status clearing.
