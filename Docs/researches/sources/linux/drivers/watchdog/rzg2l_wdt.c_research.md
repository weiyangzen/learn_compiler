# Research: sources/linux/drivers/watchdog/rzg2l_wdt.c

## Purpose
This driver supports Renesas RZ/G2L and RZ/V2M watchdog blocks. It manages oscillator/peripheral clocks, reset control, runtime PM, timeout register synchronization delays, and two different restart mechanisms.

## Important APIs/Data Structures
- `enum rz_wdt_type` distinguishes `WDT_RZG2L` from `WDT_RZV2M`.
- `struct rzg2l_wdt_priv` holds MMIO base, embedded watchdog device, reset control, clock rates, delay, clocks, and device type.
- `rzg2l_wdt_get_cycle_usec()` converts oscillator cycles and WDTSET values to microseconds.
- `rzg2l_wdt_write()` masks WDTSET and applies required synchronization delays for most registers.
- Start/stop/set_timeout/restart/ping are provided through watchdog ops.

## Control Flow
Probe maps MMIO, obtains `oscclk` and `pclk`, computes synchronization delay from both clock periods, obtains reset control, enables IRQ-safe runtime PM, initializes watchdog bounds, sets nowayout and stop-on-unregister, initializes timeout, and registers. Start resumes PM, deasserts reset, clears interrupt/lapsed state, computes the timeout counter for two consecutive overflow cycles, clears elapsed timer, and enables. Stop asserts reset and runtime-suspends. Set-timeout restarts the active watchdog to update WDTSET. Restart resumes PM; RZ/G2L forces a parity error reset through `PECR/PEEN`, while RZ/V2M resets the module, programs a zero timeout, enables, and waits for overflow.

## Dependencies
- OF compatibles `renesas,rzg2l-wdt` and `renesas,rzv2m-wdt`.
- Clocks named `oscclk` and `pclk`.
- Reset controller and runtime PM.
- Watchdog core.

## Integration Points
The driver registers a watchdog-core device with timeout, keepalive, magic close, and restart. It uses late suspend/early resume hooks to stop/restart active watchdogs and `devm_add_action_or_reset()` to disable runtime PM on teardown.

## Risks
- Timeout programming relies on oscillator rate and the two-overflow reset rule; clock misconfiguration changes real reset time.
- Updating timeout while active asserts reset and restarts the module, so failures can leave the watchdog stopped or reset asserted.
- Restart paths differ substantially by device type; wrong OF match data can use invalid parity-error registers or miss them.
- Runtime PM is marked IRQ-safe to allow restart-context register access; changes must preserve that property.

## Test/Build Signals
Build requires Renesas platform support, clk, reset, runtime PM, units helpers, and watchdog core. Runtime tests should cover both device types, active timeout changes, suspend/resume, restart, clock-rate-zero failure paths, and reset-control failures.
