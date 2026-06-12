# Research: sources/linux/drivers/rtc/rtc-s32g.c

## Purpose
This file implements the NXP S32G RTC driver. The hardware is used primarily as an alarm/wakeup counter, while reported time is derived from system real time plus accumulated sleep time rather than a full calendar counter.

## Important APIs and Data Structures
`struct rtc_priv` stores the RTC device, MMIO base, IPG and selected source clocks, SoC data, effective RTC frequency, accumulated sleep seconds, IRQ, and clock-source index. `struct rtc_soc_data` describes divider and reserved clock-source mask. `rtc_ops` includes read-time, read-alarm, set-alarm, and alarm IRQ enable callbacks.

## Control Flow
Probe allocates state, retrieves SoC match data, maps registers, initializes wake capability, selects an enabled clock source, allocates the RTC, configures clock source/dividers, gets the IRQ, calculates effective `rtc_hz`, requests the IRQ, and registers the RTC. Setting an alarm converts the requested wall-clock time into an offset from current real time minus accumulated sleep seconds, checks APIVAL range, waits for API synchronization, and writes APIVAL. The IRQ handler clears APIVAL and APIF and reports an alarm. Suspend accumulates remaining APIVAL cycles into `sleep_sec`; resume reconfigures RTC registers because they may reset.

## Dependencies
The driver depends on platform devices, MMIO, clock framework, OF match data, IRQs, polling helpers, overflow helpers, and RTC core APIs.

## Integration Points
`module_platform_driver(s32g_rtc_driver)` registers the platform driver for `nxp,s32g2-rtc`. Device wakeup is initialized in probe, and PM sleep callbacks preserve alarm offset behavior across suspend/resume.

## Risks
`rtc_clk_dts_setup()` returns `-EOPNOTSUPP` immediately when it sees a reserved clock-source index, so later source entries are not tried after a reserved one. `read_time` is not true hardware time and depends on system time plus `sleep_sec`. `alarm_irq_enable()` ignores its `enabled` argument and always enables API interrupt bits. Alarm range is constrained by 32-bit APIVAL and effective clock rate.

## Test and Build Signals
Runtime checks should cover clock-source selection, divider programming, APIVAL synchronization timeout paths, alarm offsets at zero/range limits, suspend/resume accumulation, and wake IRQ delivery. Build signals are platform-driver compilation with OF match data and PM sleep ops.
