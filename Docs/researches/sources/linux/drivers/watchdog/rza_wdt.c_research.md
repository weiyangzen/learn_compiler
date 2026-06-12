# Research: sources/linux/drivers/watchdog/rza_wdt.c

## Purpose
This driver supports Renesas RZ/A watchdog timers. It handles keyed 8-bit watchdog counter programming, variant-specific clock selector widths, and watchdog-based restart.

## Important APIs/Data Structures
- `struct rza_wdt` embeds `watchdog_device` and stores MMIO base, clock, count preload, and selected `cks` field width.
- `rza_wdt_calc_timeout()` computes the WTCNT preload for 4-bit CKS variants or uses the longest timeout for 3-bit variants.
- Register writes require magic upper-byte values for `WTCSR`, `WTCNT`, and `WRCSR`.
- OF match data chooses `CKS_4BIT` for `renesas,r7s9210-wdt` and `CKS_3BIT` for `renesas,rza-wdt`.

## Control Flow
Probe maps registers, obtains the clock, validates clock rate, initializes watchdog fields, computes either `max_timeout` or `max_hw_heartbeat_ms` depending on variant, initializes timeout, and registers the watchdog. Start stops the timer, clears overflow after a required dummy read, computes preload, enables reset, writes counter, and starts watchdog mode. Ping reloads WTCNT with the saved count. Set-timeout updates `wdev->timeout` and restarts the watchdog. Restart programs the fastest clock with one tick left, enables reset, flushes writes, and delays for overflow.

## Dependencies
- OF/platform support with RZ/A compatible strings.
- Clock framework and MMIO resource.
- Watchdog core.

## Integration Points
The driver registers with watchdog core and supports magic close, keepalive, set-timeout, and restart. For 3-bit variants with sub-second hardware maximums, it relies on `max_hw_heartbeat_ms` so watchdog core can feed hardware while exposing longer logical timeouts.

## Risks
- Keyed register writes and required dummy read before clearing overflow are hardware-sensitive.
- 3-bit variants cannot represent normal second-scale timeouts directly and depend on watchdog core's hardware heartbeat handling.
- `rza_set_timeout()` restarts the watchdog even if it was stopped, which may surprise callers expecting only configuration.
- Clock-rate assumptions determine timeout range and preload accuracy.

## Test/Build Signals
Build requires Renesas platform, clk, MMIO, and watchdog core. Runtime testing should cover both compatible variants, timeout range calculations, watchdog core heartbeat for short hardware windows, overflow clearing, and restart reset assertion.
