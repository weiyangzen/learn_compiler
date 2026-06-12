# Research: sources/linux/drivers/rtc/rtc-jz4740.c

## Purpose
This file implements the Linux RTC class driver for Ingenic JZ4740-family SoC RTC blocks. It supports current time, alarm programming, alarm/update IRQ reporting, wakeup configuration, optional system power-off through the RTC hibernate register, and optional export of a gated 32 kHz clock.

## Important APIs and Data Structures
The central state is `struct jz4740_rtc`, which stores the MMIO base, matched SoC type, RTC device, optional `clk_hw`, and a spinlock for control-register updates. `jz4740_rtc_ops` exposes `read_time`, `set_time`, `read_alarm`, `set_alarm`, and `alarm_irq_enable`. Low-level helpers include `jz4740_rtc_wait_write_ready()`, `jz4780_rtc_enable_write()`, `jz4740_rtc_reg_write()`, and `jz4740_rtc_ctrl_set_bits()`.

## Control Flow
Probe allocates state, matches the Ingenic variant, maps registers, enables the RTC clock, installs wake IRQ handling, allocates/registers an RTC device, configures wakeup timing, programs the 1 Hz regulator, and requests the IRQ. Time is represented as seconds in `JZ_REG_RTC_SEC`; reads require a scratchpad marker and repeat the seconds read until stable. Alarms write a seconds value to `JZ_REG_RTC_SEC_ALARM` and toggle alarm-enable/IRQ bits. The interrupt handler maps `1HZ` and alarm flags into RTC core events and then clears hardware status bits.

## Dependencies
The driver depends on platform resources, device-tree matching, MMIO, clocks, wake IRQ helpers, RTC core, spinlocks, and optional common clock provider support. JZ4760 and newer variants require the write-enable magic sequence before writes.

## Integration Points
Bindings are represented by the `ingenic,jz4740-rtc`, `jz4760`, `jz4770`, and `jz4780` compatibles. The driver integrates with system wakeup through `dev_pm_set_wake_irq()`, with `pm_power_off` if the DT node is a system power controller, and with common clock consumers when `#clock-cells` is present.

## Risks
`jz4740_rtc_read_time()` returns `-EINVAL` until the scratchpad marker is written by `set_time`, so first-boot behavior depends on userspace or firmware setting time. Wakeup/reset timing code masks computed tick values and should be checked against hardware expectations. The global `dev_for_power_off` and `pm_power_off` registration can conflict with another poweroff provider. The RTC range is capped at `U32_MAX` seconds.

## Test and Build Signals
Build coverage requires the relevant platform RTC Kconfig and OF/clock support. Useful runtime signals are successful RTC registration, stable time reads after setting time, alarm IRQ delivery through `rtc_update_irq()`, wake-from-suspend behavior, and optional `clk32k` provider registration.
