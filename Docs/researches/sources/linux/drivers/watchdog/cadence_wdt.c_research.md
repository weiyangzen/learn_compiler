# Research: sources/linux/drivers/watchdog/cadence_wdt.c

## Purpose
This file implements a watchdog-core driver for the Cadence watchdog timer used by Xilinx Zynq-class systems. It supports reset-on-timeout or interrupt-on-timeout mode, clock-derived counter programming, and suspend/resume.

## Important APIs/data structures
`struct cdns_wdt` contains the MMIO base, reset-mode flag, clock, selected prescaler, register lock, and embedded watchdog device. `cdns_wdt_ops` exposes start, stop, ping/reload, and set_timeout. Register definitions cover ZMR, CCR, restart, and status offsets plus required access keys.

## Control flow
Probe allocates state, maps MMIO, checks `reset-on-timeout`, optionally requests an IRQ for interrupt mode, initializes watchdog core settings, enables the clock, chooses a prescaler based on clock rate, and registers the watchdog. Start calculates the counter field from timeout, clock, and prescaler; writes access-keyed control registers; selects reset or IRQ response; and reloads the counter. Set_timeout updates the timeout then restarts. Suspend stops and disables the clock if active; resume re-enables the clock and restarts.

## Dependencies
The driver depends on platform resources, OF match `cdns,wdt-r1p2`, common clock framework, MMIO accessors, IRQ support, spinlocks, and watchdog core.

## Integration points
`watchdog_stop_on_reboot` and `watchdog_stop_on_unregister` integrate shutdown with core policy. Device tree decides reset versus interrupt behavior. Module parameters `wdt_timeout` and `nowayout` can override defaults.

## Risks
Counter calculation is tied to clock rate and prescaler choice; unsupported clock rates can clamp to the counter maximum. If reset-on-timeout is false and no IRQ is available, timeouts may only log if interrupt setup exists. Register writes require access-key bits, so partial rewrites are unsafe.

## Test/build signals
Build should cover OF, clock, and watchdog dependencies. Runtime testing should verify prescaler selection, timeout programming, interrupt mode logging, reset mode, suspend/resume with an active watchdog, and reboot/unregister stop behavior.
