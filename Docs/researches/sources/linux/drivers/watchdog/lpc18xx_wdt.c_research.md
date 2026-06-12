# Research: sources/linux/drivers/watchdog/lpc18xx_wdt.c

## Purpose
NXP LPC18xx watchdog timer driver. It handles the mandatory feed sequence, timeout conversion from watchdog clock, restart, time-left reporting, and a software feed timer for long watchdog-core intervals.

## Important APIs/data structures
- `struct lpc18xx_wdt_dev` stores watchdog_device, MMIO base, clock, rate, and a kernel timer.
- `lpc18xx_wdt_ops` implements start, stop, ping, set_timeout, get_timeleft, and restart.
- Registers include MOD, TC, FEED, and TV; feed magic bytes are `0xaa` then `0x55`.

## Control flow
Probe maps MMIO, gets/enables the clock, calculates timeout bounds from `TC_MIN/MAX` and clock divider, initializes watchdog metadata and timer, applies module heartbeat, and registers. Start programs timeout, enables reset/watchdog bits, feeds, and arms the software feed timer if needed. The timer periodically feeds hardware while watchdog core tracks longer max-heartbeat behavior. Stop clears enable and deletes the timer. Set-timeout writes TC. Restart programs the minimum timeout, enables reset, feeds, and waits.

## Dependencies
Depends on platform MMIO, OF compatible `nxp,lpc1850-wwdt`, clock framework, watchdog core, kernel timers, and reboot/unregister helpers.

## Integration points
Registers as platform driver `lpc18xx-wdt`. The watchdog core exposes userspace ABI; restart uses hardware watchdog reset.

## Risks
Feed sequence ordering is strict. Timeout conversion uses watchdog clock divided by four and must stay within TC range. Software feed timer adds lifecycle complexity and must be deleted on stop/remove. Stop may not be available once hardware is locked depending on SoC behavior.

## Test/build signals
Build with OF, clock, timer, and watchdog support. Runtime validation includes feed sequence, get-timeleft reads, timer-assisted keepalive, stop/remove cleanup, and restart reset.
