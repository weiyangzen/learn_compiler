# Research: sources/linux/drivers/watchdog/pnx4008_wdt.c

## Purpose
This file implements a watchdog-core driver for the NXP PNX4008 watchdog timer. It configures match/reset registers, supports start/stop and timeout setting, reports watchdog reset status, and provides a restart handler capable of soft or hard reset behavior.

## Important APIs/data structures
Global state holds `wdt_base`, `wdt_clk`, and `io_lock`. Register macros address timer interrupt, control, counter, match control, match output, pulse, and reset status registers. A static `watchdog_device pnx4008_wdd` uses `pnx4008_wdt_ops` with start, stop, set-timeout, and restart.

## Control flow
Probe initializes timeout from module parameter, maps resource 0, enables the clock, reads bootstatus, sets parent/nowayout/restart priority, marks `WDOG_HW_RUNNING` if the counter is enabled, and registers the watchdog. Start resets and waits for the counter to zero, programs reset behavior, match output, interrupt clear, pulse width, match timeout, and enables counting with debug stop. Stop clears control. Set-timeout updates the core field only; new hardware programming happens on next start. Restart inspects reboot command hints, forces soft reset through match output or hard reset through reset outputs, then waits for reset.

## Dependencies
The driver depends on platform MMIO resources, clock framework, spinlocks, reboot mode constants, OF matching, and watchdog core.

## Integration points
It binds `nxp,pnx4008-wdt` and platform alias `pnx4008-watchdog`. The restart handler is registered through watchdog core with priority 128.

## Risks
The static watchdog device and global base/clock make the driver single-instance. Start busy-waits for counter reset without a timeout. There is no ping callback, so keepalive support is advertised but hardware reprogramming relies on start/restart paths rather than an explicit ping operation. Timeout changes do not immediately reprogram active hardware.

## Test/build signals
Build requires watchdog core, platform bus, clocks, and OF optional support. Runtime tests should verify bootstatus, counter reset wait, match and pulse register programming, restart soft/hard command handling, active watchdog detection, and timeout changes while active.
