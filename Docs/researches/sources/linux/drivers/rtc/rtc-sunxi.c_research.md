# Research: sources/linux/drivers/rtc/rtc-sunxi.c

## Purpose
This file implements the older Allwinner A10/A20 RTC driver. It supports calendar time, a countdown-style alarm, IRQ delivery, and year-field variants for sun4i and sun7i.

## Important APIs and Data Structures
`struct sunxi_rtc_data_year` describes minimum year, maximum year, year-field mask, and leap-year bit shift. `struct sunxi_rtc_dev` stores the RTC device, device pointer, selected year data, MMIO base, and IRQ. `sunxi_rtc_ops` exposes time and alarm methods.

## Control Flow
Probe allocates state and RTC device, maps MMIO, requests the alarm IRQ, selects year parameters from OF match data, clears and disables alarm state, assigns operations, and registers the RTC. Time reads double-read YMD and HMS registers until stable, decodes fields, and rebases the hardware year offset to Linux's 1900-based year. Time writes validate the requested year range, encode date/time and leap-year bit, clear the hardware registers, write HMS and YMD, and poll access bits. Alarm programming reads current time, rejects past alarms and deltas over 255 days, converts the delta into day/hour/min/sec fields, writes the countdown alarm, enables its IRQ, and optionally enables alarm counting.

## Dependencies
Dependencies include MMIO platform resources, one IRQ, RTC core helpers, OF compatibles `allwinner,sun4i-a10-rtc` and `allwinner,sun7i-a20-rtc`, and delay/polling support.

## Integration Points
The driver registers as platform driver `sunxi-rtc`. OF match data controls date range and year-field width, with A10-style range 2010-2073 and A20-style range 1970-2225.

## Risks
The alarm hardware is relative and limited to 255 days, while `read_alarm()` reconstructs date using the current date rather than a cached absolute alarm. `sunxi_rtc_alarm_irq_enable()` only disables on false and does not enable on true outside `set_alarm()`. Register write completion depends on LOSC access bits and fixed 50 ms timeouts.

## Test and Build Signals
Build with `CONFIG_RTC_DRV_SUNXI` and both OF match entries. Runtime checks should cover both year ranges, leap-year bit programming, stable double-read behavior, set-time timeout paths, alarm rejection for past or over-255-day requests, IRQ status clearing, and user-visible alarm state.
