# Research: sources/linux/drivers/rtc/rtc-tegra.c

## Purpose
This file implements the NVIDIA Tegra internal RTC driver. It provides seconds timekeeping, Alarm0 support, IRQ handling, proc output, wake from suspend, and clock handling for OF systems.

## Important APIs and Data Structures
`struct tegra_rtc_info` stores the platform device, RTC device, MMIO base, optional clock, IRQ, and spinlock. Register macros cover busy status, seconds, shadow seconds, milliseconds, alarm registers, interrupt mask, and status. `tegra_rtc_ops` implements time, alarm, proc, and alarm IRQ callbacks.

## Control Flow
Probe maps MMIO, gets the IRQ, allocates the RTC, optionally enables the clock for OF systems, clears alarm and interrupt state, enables wakeup, requests the IRQ, and registers the RTC. Reads take the lock, read milliseconds to latch shadow seconds, then read shadow seconds. Writes wait for the RTC to be outside its periodic busy window, then write seconds. Alarm set writes zero to disable or seconds to `SECONDS_ALARM0`, then updates the interrupt mask. The IRQ handler clears masks and status on any interrupt, reports alarm or periodic flags based on status, and updates the RTC core. Suspend programs Alarm0 as the only wake source and enables IRQ wake when allowed; resume disables IRQ wake.

## Dependencies
Dependencies include MMIO resources, one IRQ, optional OF compatible `nvidia,tegra20-rtc`, ACPI ID `NVDA0280`, optional clock, RTC core helpers, and PM wake support.

## Integration Points
It registers as platform driver `tegra_rtc` for both OF and ACPI systems. `/proc/driver/rtc` integration adds a simple name line through `.proc`.

## Risks
Write timing depends on the busy-window polling logic, and `tegra_rtc_alarm_irq_enable()` ignores the return from `tegra_rtc_wait_while_busy()`. IRQ handling disables all interrupt masks on any interrupt, so re-enable paths must be correct. Alarm read treats an alarm seconds value of zero as disabled, preventing an epoch alarm representation.

## Test and Build Signals
Build with OF and ACPI match tables. Runtime checks should include shadow-second read consistency, busy-timeout diagnostics, set-time read-back, Alarm0 IRQ delivery, interrupt mask clearing, suspend wake behavior, shutdown interrupt disable, and 32-bit range boundaries.
