# Research: sources/linux/drivers/rtc/rtc-st-lpc.c

## Purpose
This file implements ST's LPC RTC mode, using the low-power timer and low-power alarm registers as an RTC class device.

## Important APIs and Data Structures
`struct st_rtc` stores the RTC device, cached alarm, clock and rate, MMIO base, IRQ enable flag, spinlock, and IRQ number. `st_rtc_ops` implements time, alarm, and alarm IRQ callbacks. LPC register offsets cover timer LSB/MSB/start, alarm LSB/MSB/start, and watchdog-gated control.

## Control Flow
Probe reads `st,lpc-mode` and only binds in `ST_LPC_MODE_RTC`, allocates state and RTC device, maps MMIO, maps and requests an IRQ with `IRQF_NO_AUTOEN`, enables IRQ wake, enables the clock, captures the clock rate, sets wake capability, computes the RTC range from counter width divided by clock rate, and registers the device. Time reads take a stable 64-bit timer snapshot and divide by the clock rate. Time writes multiply seconds by the clock rate and write the timer start registers. Alarm writes cache the requested wall-clock alarm, compute a delta from current time, convert it to ticks, program the low-power alarm via watchdog-gated writes, and toggles the IRQ.

## Dependencies
Dependencies include OF mode configuration from `dt-bindings/mfd/st-lpc.h`, MMIO resources, IRQ mapping, an enabled clock, RTC core helpers, and platform compatible `st,stih407-lpc`.

## Integration Points
The driver integrates with the broader ST LPC MFD block by refusing non-RTC modes. It uses IRQ wake for alarm wakeups and the RTC core's alarm cache semantics.

## Risks
Alarm programming subtracts current seconds from alarm seconds without rejecting past alarms, so underflow could program a very large delta. The hardware alarm is relative, while the RTC core API is absolute, making cached alarm state important. Suspend clears alarm hardware when wakeup is not enabled; resume clears cached alarm state.

## Test and Build Signals
Build with `CONFIG_RTC_DRV_ST_LPC` and LPC DT bindings. Runtime checks should cover mode filtering, clock-rate-derived range, time conversion accuracy at the configured clock, alarm IRQ enable/disable, wake from suspend, and past-alarm behavior.
