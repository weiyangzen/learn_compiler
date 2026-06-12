# Research: sources/linux/drivers/watchdog/starfive-wdt.c

## Purpose
This driver supports StarFive JH7100 and JH7110 watchdog variants. It abstracts their register layout differences, manages APB/core clocks and resets, supports runtime PM, optional early enablement, get-timeleft, and watchdog start/stop/keepalive operations.

## Important APIs/data structures
`struct starfive_wdt_variant` describes register offsets, unlock key, enable/reset bit positions, interrupt-clear behavior, and double-timeout semantics. `struct starfive_wdt` stores the watchdog device, lock, base, clocks, variant, frequency, count, and saved reload. Main callbacks are `starfive_wdt_pm_start()`, `starfive_wdt_pm_stop()`, `starfive_wdt_keepalive()`, `starfive_wdt_set_timeout()`, and `starfive_wdt_get_timeleft()`.

## Control flow
Probe maps registers, obtains clocks, enables runtime PM or clocks, deasserts resets, selects variant data from OF, reads core clock rate, computes max timeout, initializes and programs timeout, sets nowayout and stop policies, then either starts immediately for `early_enable` or stops and releases runtime PM. Keepalive unlocks, clears pending interrupt if required, reloads count, and relocks. Suspend saves count and stops; resume restores and restarts if active.

## Dependencies
The driver depends on platform MMIO resources, OF match data, clocks, reset arrays, runtime/system PM, spinlocks, `readl_poll_timeout_atomic()`, and watchdog core.

## Integration points
It matches `starfive,jh7100-wdt` and `starfive,jh7110-wdt`, uses watchdog core registration directly, and sets stop-on-reboot/unregister. Runtime PM callbacks gate both clocks.

## Risks
JH7110 uses double-timeout behavior, so timeout count and timeleft calculations deliberately halve/add count. `starfive_wdt_set_timeout()` disables and re-enables the watchdog even if inactive, which relies on clocks being available. Error paths after runtime PM enable must balance clock/PM state carefully.

## Test/build signals
Build should exercise both variant tables and PM macros. Runtime tests should cover both compatible strings, zero clock rate, reset failure, early enable, runtime PM on/off configurations, suspend/resume reload preservation, interrupt-clear polling failure, and timeout max calculations.
