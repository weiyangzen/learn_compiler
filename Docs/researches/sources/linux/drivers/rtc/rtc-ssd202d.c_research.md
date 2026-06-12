# Research: sources/linux/drivers/rtc/rtc-ssd202d.c

## Purpose
This file implements the RTC driver for MStar/SigmaStar SSD202D SoCs. It exposes a seconds-based clock using an RTC base value plus a counter, with no alarm support.

## Important APIs and Data Structures
`struct ssd202d_rtc` stores the RTC device and MMIO base. The driver defines control, iso-control, data, counter, and test registers. Helpers implement the special `iso_en` gating sequence required to move values between the APB-visible side and the RTC domain.

## Control Flow
Probe allocates state, maps MMIO, allocates the RTC device, sets operations and a 32-bit range, stores private data, and registers the device. Reading checks the SW enable flag through `ssd202d_rtc_read_reg()`, reads the base value and counter through gated transfers, adds them, and converts seconds to `rtc_time`. Setting writes the base seconds value, resets the counter through gated control writes, and writes the SW enable flag. The iso-control helper writes a fixed sequence, polls acknowledgements, waits for `iso_en`, and delays before returning.

## Dependencies
The driver depends on MMIO resources, `read_poll_timeout()`, RTC core helpers, and OF compatible `mstar,ssd202d-rtc`.

## Integration Points
It registers as platform driver `ssd202d-rtc`. The main integration is direct hardware programming; there are no IRQ, clock, wake, nvmem, or PM hooks in this file.

## Risks
The iso-control sequence is hardware-specific and timing-sensitive. Some helper functions ignore return values from `ssd202d_rtc_isoctrl()`, so transfer failures may be silent in read/write paths. The RTC must be enabled by SW or reads return `-EINVAL`. The supported time range is 32-bit seconds.

## Test and Build Signals
Build with `CONFIG_RTC_DRV_SSD202D` and OF matching. Runtime checks should include iso-control timeout diagnostics, read behavior before SW enable, set-time followed by base/counter read-back, counter reset behavior, and range behavior near `U32_MAX`.
