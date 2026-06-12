# Research: sources/linux/drivers/rtc/rtc-zynqmp.c

## Purpose
This file implements the Xilinx Zynq UltraScale+ MPSoC RTC driver. It supports seconds-counter timekeeping, separate second/alarm IRQs, alarm wakeup, battery-switch enablement, and RTC offset calibration with fractional ticks.

## Important APIs/Data Structures
- Register macros cover set/read time, calibration, current time/tick, alarm, interrupt status/mask/enable/disable, and control.
- `struct xlnx_rtc_dev` stores RTC device, MMIO base, alarm and second IRQs, optional RTC clock, and calibration frequency.
- `xlnx_rtc_ops` provides time, alarm, alarm IRQ, and offset callbacks.
- Calibration uses `RTC_CALIB_DEF`, `RTC_CALIB_MASK`, `RTC_FR_EN`, `RTC_FR_DATSHIFT`, `RTC_FR_MAX_TICKS`, and ppb conversion constants.

## Control Flow
Probe allocates state, allocates the RTC with `range_max = U32_MAX`, maps MMIO, clears stale alarm status, detects whether a future alarm was already programmed, requests named `"alarm"` and `"sec"` IRQs, obtains an optional clock or `calibration` DT property, initializes calibration if unset, enables battery backup in `RTC_CTRL`, re-enables a retained valid alarm, marks the device wake-capable, and registers the RTC. Set-time writes `time + 1` to compensate for hardware transfer latency and clears the seconds interrupt status; read-time chooses `RTC_CUR_TM` after a seconds tick or `RTC_SET_TM_RD - 1` before that tick. Alarm programming writes `RTC_ALRM` and toggles the alarm interrupt. IRQ enable clears any latched alarm status with a one-second timeout before enabling. Offset read/write convert between ppb and second/fractional tick calibration fields.

## Dependencies
The driver depends on platform MMIO, named platform IRQs, optional clk support, OF properties, RTC core, jiffies/time helpers, and PM operations.

## Integration Points
The platform driver uses `KBUILD_MODNAME` as its name and matches `"xlnx,zynqmp-rtc"`. Generic RTC sysfs exposes offset because `set_offset` is implemented. Wakealarm behavior is integrated through `enable_irq_wake()` on the alarm IRQ.

## Risks
The +1/-1 set-time workaround depends on precise interrupt-status semantics. Resume unconditionally enables alarm IRQs when not wake-capable, which may re-enable an alarm disabled before suspend. Calibration arithmetic must handle negative fractional offsets carefully to avoid out-of-range tick values. `clk_get_rate()` on a missing optional clock returns zero, so DT calibration fallback is important.

## Test/Build Signals
Build requires Xilinx platform support plus RTC, OF, clk, and MMIO helpers. Runtime signals include named IRQ acquisition, valid calibration value, correct retained-alarm re-enable behavior, second/alarm interrupt status handling, set/read time immediately after setting, and RTC offset sysfs round trips.
