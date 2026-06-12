# Research: sources/linux/drivers/rtc/rtc-lpc32xx.c

## Purpose
This file implements the RTC driver for NXP LPC32xx SoCs. It exposes a seconds counter as RTC time, supports match0-based alarms, and includes suspend/resume and freeze/thaw handling.

## Important APIs and Data Structures
`struct lpc32xx_rtc` stores MMIO base, IRQ, alarm-enabled state, RTC device, and a spinlock. `lpc32xx_rtc_ops` provides read/set time, read/set alarm, and alarm IRQ enable. Register definitions cover up/down counters, match registers, control, interrupt status, a key register, and SRAM.

## Control Flow
Probe maps registers, initializes the RTC if the key register has not been programmed, clears match/status state, writes the key to avoid reinitialization on reset, allocates/registers the RTC device, then optionally requests the IRQ and marks the device wake-capable. Time reads convert `UCOUNT` seconds to `struct rtc_time`. Time writes disable counting, update `UCOUNT` and complementary `DCOUNT`, then restore control state. Alarm writes disable match0, write match time, clear pending status, and enable match0 if requested. The IRQ handler disables match0, moves the match value to `0xffffffff`, clears status, and reports `RTC_AF`.

## Dependencies
The driver uses platform MMIO and IRQ resources, RTC core, OF matching, raw MMIO accessors, spinlocks, and optional PM callbacks.

## Integration Points
It binds to `nxp,lpc3220-rtc` or platform alias `rtc-lpc32xx`. Wakeup support is enabled only when an IRQ is successfully requested. PM callbacks manage IRQ wake and disable/re-enable match0 during hibernation freeze/thaw.

## Risks
If no IRQ is available, the driver still registers RTC time operations but alarm wake/interrupt behavior is degraded. The alarm state is mirrored in `alarm_enabled`; register and software state must remain synchronized across freeze/thaw and IRQ handling. Time range is `U32_MAX` seconds. Raw MMIO access means ordering assumptions are hardware-specific.

## Test and Build Signals
Build should cover OF and PM-enabled configurations. Runtime signals include first-boot key initialization, `UCOUNT`/`DCOUNT` consistency after setting time, match0 alarm delivery and auto-disarm, wake-from-suspend behavior, and freeze/thaw preserving the requested alarm state.
