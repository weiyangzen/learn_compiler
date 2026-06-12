# Research: sources/linux/drivers/rtc/rtc-stmp3xxx.c

## Purpose
This file implements the Freescale/Sigmatel STMP3xxx RTC driver. It supports a seconds counter, alarm IRQ, persistent alarm wake bits, crystal source configuration, optional watchdog child device registration, and suspend/resume cleanup.

## Important APIs and Data Structures
`struct stmp3xxx_rtc_data` holds the RTC device, MMIO base, and alarm IRQ. Register definitions cover control/status, seconds, alarm, watchdog, and persistent registers. `stmp3xxx_rtc_ops` exposes time and alarm operations. When `CONFIG_STMP3XXX_RTC_WATCHDOG` is enabled, `stmp3xxx_wdt_pdata` exports a timeout setter to a child watchdog platform device.

## Control Flow
Probe maps MMIO, checks `RTC_PRESENT`, avoids resetting the RTC if the watchdog is running, otherwise resets the block, determines 32 kHz crystal configuration from fuses or `stmp,crystal-freq`, programs persistent clock-source bits, clears alarm and interrupt bits, allocates and registers the RTC, requests the alarm IRQ, then optionally registers the watchdog child. Time reads and writes wait for the seconds register to be non-stale. Alarm writes store seconds in the alarm register and toggle persistent alarm and IRQ enable bits. The IRQ handler clears alarm status and reports `RTC_AF`. Resume resets the block and clears alarm wake bits.

## Dependencies
The driver depends on MMIO resources, `stmp_reset_block()` and STMP SET/CLR register offsets, OF compatible `fsl,stmp3xxx-rtc`, optional watchdog support, and RTC core helpers.

## Integration Points
It integrates with the RTC core, optional `stmp3xxx_rtc_wdt` watchdog child, and power-management persistent bits that control wake from low-power states.

## Risks
Resetting the RTC would stop a running watchdog, so probe intentionally skips reset when watchdog enable is detected. Crystal detection can be wrong if fuses are not programmed, requiring DT override. Stale register synchronization has bounded polling and can fail with `-ETIME`. Resume resets may disturb state if not matched to hardware expectations.

## Test and Build Signals
Build with and without `CONFIG_STMP3XXX_RTC_WATCHDOG`. Runtime tests should cover RTC-present detection, seconds stale timeout handling, 32000 Hz and 32768 Hz clock-source paths, no-crystal fallback warning, alarm IRQ delivery, watchdog-running probe path, and resume alarm-bit cleanup.
