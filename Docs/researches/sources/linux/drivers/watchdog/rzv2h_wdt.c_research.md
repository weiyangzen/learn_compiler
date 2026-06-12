# Research: sources/linux/drivers/watchdog/rzv2h_wdt.c

## Purpose
This driver supports Renesas RZ/V2H(P), RZ/T2H, and RZ/N2H style watchdogs. It handles variant-specific clock sources, timeout-cycle settings, optional debug-control count-stop registers, reset controls, and watchdog restart.

## Important APIs/Data Structures
- `struct rzv2h_of_data` describes per-compatible clock divider fields, timeout cycles, count source, and whether `WDTDCR` exists.
- `struct rzv2h_wdt_priv` stores MMIO bases, clocks, reset control, embedded watchdog device, and selected OF data.
- `rzv2h_wdt_ping()` refreshes the down-counter with the required `0x00` then `0xff` sequence.
- `rzv2h_wdt_setup()` writes WDTCR, WDTRCR, and WDTSR before first refresh.
- Optional `rzt2h_wdt_wdtdcr_count_stop/start()` controls debug count stop.

## Control Flow
Probe selects OF data, maps the main resource, gets prepared `pclk` and optional `oscclk`, obtains optional reset control, selects the count clock, computes `max_hw_heartbeat_ms`, enables runtime PM, optionally maps and initializes `WDTDCR`, fills watchdog fields, sets nowayout and stop-on-unregister, initializes timeout, and registers. Start resumes PM, deasserts reset, waits for clock halt handling, programs WDTCR for maximum divider/window, optionally starts WDTDCR counting, and pings to start counting. Stop asserts reset, optionally stops WDTDCR counting, and runtime-suspends. Restart enables clocks/reset if inactive or resets the module if active, programs the shortest timeout/window, starts optional WDTDCR counting, pings, and waits briefly for underflow.

## Dependencies
- OF compatibles `renesas,r9a09g057-wdt` and `renesas,r9a09g077-wdt`.
- Clocks `pclk` and optional `oscclk`, optional reset controller.
- Optional second MMIO resource for `WDTDCR` on RZ/T2H-like variants.
- Runtime PM and watchdog core.

## Integration Points
The driver registers with watchdog core and uses `max_hw_heartbeat_ms` for hardware-feed scheduling. It supports restart but not a normal `.set_timeout` op; logical timeouts are handled by watchdog core relative to the hardware heartbeat. It uses runtime PM but manually enables clocks in restart when watchdog is inactive.

## Risks
- WDTCR/WDTRCR are writable only once between reset release and first refresh; active restart must reset the module before reconfiguration.
- Variant data must match hardware or the driver can choose the wrong count source, divider, or missing/present debug register behavior.
- If `COUNT_SOURCE_LOCO` is selected but `oscclk` is absent, `clk_get_rate(count_clk)` would be unsafe; correct bindings are required.
- Stop asserts reset, so platform reset-control semantics are part of normal watchdog disable.

## Test/Build Signals
Build requires clk, reset, runtime PM, OF/platform, units helpers, and watchdog core. Runtime tests should cover both compatible variants, optional WDTDCR mapping, inactive and active restart paths, refresh sequence ordering, and max hardware heartbeat calculation.
