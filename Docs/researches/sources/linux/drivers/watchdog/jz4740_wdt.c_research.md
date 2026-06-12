# Research: sources/linux/drivers/watchdog/jz4740_wdt.c

## Purpose
Ingenic JZ4740 watchdog driver using the SoC timer-counter-unit watchdog channel. It supports start, stop, ping, timeout programming, and restart.

## Important APIs/data structures
- `struct jz4740_wdt_drvdata` stores watchdog_device, mapped registers, and clock.
- `jz4740_wdt_ops` implements start, stop, ping, set_timeout, and restart.
- Module parameters: `heartbeat` and `nowayout`.

## Control flow
Probe allocates state, maps MMIO, gets/enables the watchdog clock, initializes timeout limits/defaults, applies module timeout, sets nowayout, and registers the watchdog. Set-timeout converts seconds to clock ticks and writes the timeout data register. Start sets timeout, pings, then enables counting. Ping resets the counter. Stop disables the watchdog. Restart sets a minimal timeout, starts the watchdog, and waits for reset.

## Dependencies
Depends on platform MMIO, OF compatible `ingenic,jz4740-watchdog`, clock framework, watchdog core, and register definitions from the JZ timer block.

## Integration points
The platform driver name is `jz4740-wdt`. It exposes watchdog core userspace ABI and restart-handler support through the watchdog op.

## Risks
Timeout conversion relies on the clock rate and maximum heartbeat. Restart waits indefinitely for hardware reset. Clock enable/disable ordering matters because register access depends on the watchdog clock.

## Test/build signals
Build with Ingenic platform, clock, OF, and watchdog support. Runtime signals include successful clock acquisition, timeout range setup, start/stop/ping register behavior, and restart reset.
