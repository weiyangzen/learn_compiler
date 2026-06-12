# Research: sources/linux/drivers/rtc/rtc-sh.c

## Purpose
This file implements the SuperH and Renesas RZ/A on-chip RTC driver. It supports BCD calendar time, wildcard-capable alarms, wakeup IRQs, and platform-specific year-width capabilities.

## Important APIs and Data Structures
`struct sh_rtc` stores MMIO base, alarm IRQ, clock, RTC device, spinlock, and capability flags. Capability bits determine whether the hardware has a 4-digit year register. `sh_rtc_ops` provides time and alarm operations plus `alarm_irq_enable`.

## Control Flow
Probe allocates state, locates IRQs and IO or memory resources, maps registers, obtains an optional clock, allocates the RTC device, applies platform capability data on SuperH, requests the alarm IRQ, disables carry and alarm interrupts, sets range based on year capability, registers the RTC, and enables device wakeup. `read_time()` clears and checks the carry flag, reads the 64 Hz counter before and after the calendar fields, and retries if a rollover was detected. `set_time()` stops and resets the RTC, writes BCD fields, then restarts it. Alarm read/write use the alarm enable bit embedded in each BCD alarm register, with negative values representing ignored fields. The IRQ handler clears `RCR1_AF` and reports `RTC_AF`.

## Dependencies
The driver depends on platform resources, optional OF compatible `renesas,sh-rtc`, optional SuperH platform data from `asm/rtc.h`, clock API support, and RTC/BCD helpers.

## Integration Points
It registers as platform driver `sh-rtc` through `module_platform_driver_probe()`. Wake capability is provided through the alarm IRQ. Non-OF systems can pass `sh_rtc_platform_info` capabilities.

## Risks
Register width and bit-inversion quirks vary by architecture, controlled through compile-time definitions. Runtime unbind is intentionally constrained because remove is in exit text. Calendar reads rely on carry-flag and 64 Hz consistency logic; weakening that can create off-by-one-second reads during rollover. Alarm year comparison is not supported.

## Test and Build Signals
Build signals include both SuperH and non-SuperH configurations and absence of modpost section mismatch warnings. Runtime checks should include rollover-safe reads, wildcard alarm fields, wake IRQ enable/disable over suspend, and range enforcement for 2-digit versus 4-digit year hardware.
