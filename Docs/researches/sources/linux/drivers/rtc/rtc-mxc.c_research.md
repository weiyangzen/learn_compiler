# Research: sources/linux/drivers/rtc/rtc-mxc.c

## Purpose
This driver supports older Freescale i.MX/MXC RTC blocks, including i.MX1 and i.MX21 variants. It maps day/hour/minute/second counters into RTC framework time and alarm operations.

## Important APIs/Data Structures
- `enum imx_rtc_type` distinguishes IMX1 and IMX21 layouts/ranges.
- `struct rtc_plat_data` stores RTC device, MMIO base, IRQ, reference/IPG clocks, cached alarm, and device type.
- `get_alarm_or_time()` and `set_alarm_or_time()` convert split day/time registers to seconds and back.
- `mxc_rtc_ops` exposes read/set time, read/set alarm, and alarm IRQ enable.

## Control Flow
Probe gets match data, maps MMIO, allocates the RTC, configures range and optional start-time behavior, enables IPG and reference clocks, validates reference clock rate, enables the RTC, obtains and requests the IRQ if available, configures wake IRQ, and registers. Time reads double-sample the split registers to avoid rollover. Time writes repeat until the readback matches the requested seconds. Alarm writes clear interrupt status, program alarm registers, cache the alarm, and toggle alarm interrupt enable. The IRQ handler masks status with enabled bits, clears status, reports alarm or periodic events, and disables alarm interrupts after an alarm.

## Dependencies
The driver depends on platform MMIO, two named clocks (`ipg`, `ref`), OF compatibles `fsl,imx1-rtc` and `fsl,imx21-rtc`, PM wakeirq helpers, and RTC class APIs.

## Integration Points
The RTC core uses a range determined by day-counter width. For i.MX1, `start_secs` defaults to the beginning of the current year unless overridden by device tree. Wakeup uses `dev_pm_set_wake_irq()` when an IRQ exists.

## Risks
The interrupt handler takes `rtc->irq_lock` and calls `mxc_rtc_irq_enable()`, which also takes that lock, making locking worth close review. Reference clock rates outside 32768, 32000, or 38400 Hz fail probe. If no IRQ is available, alarm operations remain present but hardware alarm interrupt behavior is limited.

## Test/Build Signals
Build with clock, platform, OF, PM wakeirq, and RTC support. Runtime tests should verify both compatibles, clock-rate validation, read/write stability across rollover, one-shot alarm delivery, wake IRQ setup, and no-IRQ degradation.
