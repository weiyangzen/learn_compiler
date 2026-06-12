# Research: sources/linux/drivers/watchdog/orion_wdt.c

## Purpose
This file implements the watchdog-core driver for Marvell Orion, Kirkwood, Dove, Armada 370/XP/375/380 watchdog variants. It abstracts per-SoC register layout, clock setup, reset-output control, optional panic IRQs, and optional pretimeout IRQs.

## Important APIs/data structures
`struct orion_watchdog_data` contains per-compatible offsets, enable bits, RSTOUT bits, clock initializer, enabled predicate, and start/stop callbacks. `struct orion_watchdog` embeds the watchdog device and stores timer, RSTOUT, RSTOUT mask, clock, clock rate, and data table pointer. `orion_wdt_ops` provides start, stop, ping, and get-timeleft.

## Control flow
Probe selects match data, maps the timer and SoC-specific reset-output resources, initializes the appropriate clock path, calculates max timeout from the clock rate and 32-bit counter, initializes timeout, sets driver data, stops inactive hardware or marks running hardware as `WDOG_HW_RUNNING`, requests optional timeout and pretimeout IRQs, applies nowayout, and registers the watchdog. Start, stop, and enabled dispatch through SoC-specific callbacks. Ping reloads the watchdog counter and, when pretimeout is enabled, timer1. Pretimeout IRQ clears timer status and notifies watchdog core; the main IRQ panics on timeout.

## Dependencies
The driver depends on OF match data, MMIO mapping, Marvell timer/RSTOUT register layouts, clock APIs, optional IRQs, watchdog core, and `atomic_io_modify()`.

## Integration points
Device-tree compatibles select between `orion_data`, `armada370_data`, `armadaxp_data`, `armada375_data`, and `armada380_data`. Older Orion bindings may omit the RSTOUT resource, so the driver falls back to a hardcoded internal-register offset for compatibility.

## Risks
The single global `orion_wdt_info` has its options mutated when a pretimeout IRQ is present, which can affect all instances if multiple devices existed. RSTOUT mapping differs by SoC and a bad device tree can disable reset assertion even while the timer runs. Counter programming multiplies timeout by clock rate, so max-timeout calculation must avoid overflow. The timeout IRQ handler panics immediately.

## Test/build signals
Build signals include OF, clock, IRQ, and watchdog dependencies. Runtime signals include correct compatible selection, max timeout matching clock rate, optional pretimeout events, watchdog reset-output enable/disable on each SoC family, fallback warning for legacy RSTOUT mapping, and clock cleanup on probe failure/remove.
