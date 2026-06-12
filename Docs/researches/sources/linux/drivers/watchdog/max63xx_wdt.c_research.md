# Research: sources/linux/drivers/watchdog/max63xx_wdt.c

## Purpose
Driver for Maxim MAX63xx external watchdog chips. It selects one of several discrete timeout tables and controls the watchdog through memory-mapped GPIO-style bits.

## Important APIs/data structures
- `struct max63xx_wdt` holds watchdog_device, mapped control address, timeout table entry, and ping/set callbacks.
- `struct max63xx_timeout` maps seconds to chip `WDSET` values.
- Tables cover MAX6369, MAX6371, and MAX6373 timeout options.
- Module parameters: `heartbeat`, `nowayout`, and `nodelay`.

## Control flow
Probe selects chip data from platform/OF ID, chooses the closest timeout table entry, initializes MMIO control access, sets watchdog limits and nowayout, optionally starts without delay, and registers the watchdog. Start sets the configured WDSET value. Ping toggles the WDI bit. Stop writes the disabled WDSET value where supported. Timeout is generally fixed by selected table entry rather than a dynamic set-timeout op.

## Dependencies
Depends on platform resources, optional OF matching, MMIO access to chip control lines, watchdog core, and chip-specific timeout tables.

## Integration points
Matches platform IDs and OF compatibles for MAX63xx variants. The watchdog core exposes userspace ABI while platform data/resources define how the external chip is wired.

## Risks
Timeout choices are discrete and chip-specific, so requested heartbeat may be rounded. Some variants or wiring may not support disabling. External watchdog behavior depends on board-level GPIO/MMIO wiring. `nodelay` changes startup timing assumptions.

## Test/build signals
Build with platform/OF and watchdog support. Runtime tests should confirm selected timeout table entry, MMIO WDI toggling, start/stop behavior for the variant, and actual external reset timing.
