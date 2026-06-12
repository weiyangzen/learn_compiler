# Research: sources/linux/drivers/rtc/rtc-mpc5121.c

## Purpose
This driver supports the built-in RTC blocks on Freescale MPC5121 and MPC5200 systems. It exposes wall-clock time, minute-resolution alarms, and update/alarm interrupt handling through the RTC class.

## Important APIs/Data Structures
- `struct mpc5121_rtc_regs` maps the hardware register layout, including set registers, alarm registers, interrupt status, `target_time`, `actual_time`, and `keep_alive`.
- `struct mpc5121_rtc_data` stores mapped registers, two IRQ mappings, the `rtc_device`, and a cached `rtc_wkalrm`.
- Two operation tables are used: `mpc5121_rtc_ops` for offset-based MPC5121 time and `mpc5200_rtc_ops` for direct calendar time.
- `mpc5121_rtc_update_smh()` keeps second/minute/hour registers synchronized so alarms work.

## Control Flow
Probe maps registers, enables wakeup, maps/request two OF IRQs, allocates the RTC, selects MPC5121 or MPC5200 ops by compatible string, sets range and minute-alarm feature flags, then registers the RTC. MPC5121 time is `actual_time + target_time`, because `actual_time` is read-only and `target_time` is used as a Linux-time offset. MPC5200 reads and writes calendar fields directly. Alarm setup writes only minute/hour hardware registers and caches the rest of the alarm in software.

## Dependencies
The driver depends on OF IRQ mapping, MMIO accessors (`in_8`, `out_8`, `in_be16`, `in_be32`, `out_be32`), the platform bus, and RTC class APIs.

## Integration Points
Device tree compatibles are `fsl,mpc5121-rtc` and `fsl,mpc5200-rtc`. The first OF IRQ is used for update/periodic events and the second for alarms. Wakeup capability is enabled at probe.

## Risks
The alarm hardware only stores hour and minute, so date fields are forced to `-1` and accuracy is minute-limited. IRQ mappings must be disposed on probe failure and remove, which this driver handles manually. MPC5121's use of `target_time` as an offset is a driver-specific workaround with a reduced `U32_MAX` exposed range. The probe does not appear to tolerate missing IRQs.

## Test/Build Signals
Useful checks are build coverage for the OF platform driver, boot logs for battery/oscillator warnings from `keep_alive`, RTC read/write validation on both compatible paths, and alarm tests that verify minute-level firing plus `RTC_AF`. Unbind/remove testing should confirm interrupt masking and irq mapping disposal.
