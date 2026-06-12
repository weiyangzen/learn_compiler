# Research: sources/linux/drivers/rtc/rtc-sc27xx.c

## Purpose
This file implements the Spreadtrum SC27xx PMIC RTC driver. It exposes wall-clock time, normal alarms that can power on the system, auxiliary alarms for deep-sleep wake, and validity tracking after RTC power loss.

## Important APIs and Data Structures
`struct sprd_rtc` stores the RTC device, parent regmap, device pointer, register base offset, IRQ, and a `valid` flag. `enum sprd_rtc_reg_types` distinguishes time, normal alarm, and auxiliary alarm register groups. The `rtc_class_ops` implement time, alarm, and alarm IRQ operations.

## Control Flow
Probe obtains the parent regmap, reads the `reg` offset from DT, gets the IRQ, allocates the RTC device, checks whether a persistent poweroff alarm flag requires interrupt re-enable, checks whether power loss invalidated time, requests a threaded IRQ, enables wakeup, and registers the RTC. Time and normal alarm writes go through `sprd_rtc_set_secs()`, which decomposes seconds into day/hour/min/sec update registers and polls update-complete bits. Alarm setting chooses the normal alarm only when the RTC core AIE timer matches the requested alarm; otherwise it programs the auxiliary alarm for wake-only use. IRQ handling clears alarm interrupt bits and reports `RTC_AF`.

## Dependencies
The driver depends on a parent regmap, OF compatible `sprd,sc2731-rtc`, a valid `reg` property, one platform IRQ, and `regmap_read_poll_timeout()` for slow always-on-domain synchronization.

## Integration Points
It integrates with the RTC core as platform driver `sprd-rtc` and with the PMIC/MFD parent through `dev_get_regmap()`. The persistent `SPRD_RTC_POWEROFF_ALM_FLAG` in SPG storage bridges boot-time alarm recovery.

## Risks
Time is invalid after a power-down reset until `set_time()` clears and rewrites power status. Register synchronization can take about 125 ms, so timeout values are part of correctness. Normal and auxiliary alarms have different power semantics; changing the selection logic can break power-on alarms or deep-sleep wake events. Alarm lock/unlock writes require the exact key pattern.

## Test and Build Signals
Build with `CONFIG_RTC_DRV_SC27XX` and matching Spreadtrum PMIC regmap support. Runtime checks should include invalid-time detection after simulated power loss, normal alarm wake from power-down, auxiliary wake from suspend, timeout-free set-time and set-alarm paths, and IRQ status clearing.
