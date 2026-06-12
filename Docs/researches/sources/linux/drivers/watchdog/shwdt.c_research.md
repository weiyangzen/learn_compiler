# Research: sources/linux/drivers/watchdog/shwdt.c

## Purpose
This driver supports the integrated watchdog found in SuperH processors. It uses the kernel watchdog framework for user-facing operations while maintaining a fast internal timer that repeatedly clears the hardware counter as long as user space keeps meeting the configured heartbeat deadline.

## Important APIs/data structures
`struct sh_wdt` stores the mapped register base, device, optional clock, spinlock, and kernel timer. `sh_wdt_dev` is the single `struct watchdog_device`. Key callbacks are `sh_wdt_start()`, `sh_wdt_stop()`, `sh_wdt_keepalive()`, and `sh_wdt_set_heartbeat()`. The internal `sh_wdt_ping()` timer function services hardware until `next_heartbeat` expires.

## Control flow
Probe rejects per-CPU platform IDs, allocates state, maps the resource, obtains an optional clock, initializes timeout and drvdata, registers the watchdog, initializes the timer, and enables runtime PM. Start enables PM and clock, schedules the internal timer, configures WTCSR/RSTCSR bits, and clears the counter. User pings only extend `next_heartbeat`; the timer performs actual hardware resets. Stop deletes the timer, clears enable bits, disables the clock, and releases runtime PM.

## Dependencies
The file depends on `asm/watchdog.h` for SuperH register helpers and bit definitions, platform resources, clock and runtime PM APIs, timer infrastructure, spinlocks, and watchdog core registration.

## Integration points
It registers as platform driver `sh-wdt`, exports a platform alias, and uses the generic watchdog device ABI. Shutdown calls `sh_wdt_stop()` directly, and remove unregisters from watchdog core.

## Risks
The design relies on jiffy timing being fine enough for millisecond-scale hardware overflow periods, as documented in the source comments. `heartbeat` and `next_heartbeat` are global, so the driver is inherently single-instance. Optional clock handling sets the clock pointer to `NULL`, so platform clock helpers must tolerate that path.

## Test/build signals
Build signals include references to SuperH-specific watchdog helpers and `CONFIG_CPU_SH2` conditional code. Runtime validation should check invalid divisor fallback, invalid heartbeat fallback, start/stop, user keepalive deadline loss, runtime PM transitions, and platform shutdown.
