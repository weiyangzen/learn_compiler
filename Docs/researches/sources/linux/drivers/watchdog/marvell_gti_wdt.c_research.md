# Research: sources/linux/drivers/watchdog/marvell_gti_wdt.c

## Purpose
Marvell GTI watchdog driver for OcteonTX2/CN10K-style timer blocks. It uses a GTI timer as a watchdog with mandatory pretimeout interrupt followed by reset.

## Important APIs/data structures
- `struct gti_wdt_priv` stores watchdog_device, MMIO base, clock, selected timer index, clock frequency, and match data.
- `struct gti_match_data` supplies number of GTI timers per SoC.
- `gti_wdt_ops` implements start, stop, ping, set_timeout, and set_pretimeout.
- Register fields control watchdog mode, length, count, interrupt enable/status, and poke reload.

## Control flow
Probe maps MMIO, enables the GTI clock and reads its rate, selects the last timer by default or `marvell,wdt-timer-index`, computes max pretimeout/timeout from counter width and clock, initializes watchdog metadata, programs the default timeout, registers the watchdog, and requests the interrupt. Set-timeout makes pretimeout one third of timeout and writes LEN/CNT fields in 1024-cycle units. Start requires nonzero pretimeout, clears pending interrupt, enables interrupt, and sets watchdog mode to interrupt plus reset. Ping writes the poke register. Stop disables interrupt and clears mode. Interrupt handler clears pending status and notifies watchdog pretimeout.

## Dependencies
Depends on OF match data, platform MMIO and IRQ resources, clock framework, 64-bit MMIO accessors, watchdog core, and devm cleanup actions.

## Integration points
Matches `marvell,cn9670-wdt` and `marvell,cn10624-wdt`. Integrates with watchdog core pretimeout notification and platform IRQ handling. Device tree can choose which GTI timer backs the watchdog.

## Risks
Pretimeout is required and tied to one third of timeout, so unsupported values are rejected. Counter conversion truncation/saturation must preserve hardware limits. Incorrect timer index can collide with other GTI users. Interrupt registration occurs after watchdog registration, so probe failure after registration relies on devm cleanup.

## Test/build signals
Build with OF, clk, IRQ, and watchdog support. Runtime tests should verify timer-index selection, clock-derived max timeout, pretimeout interrupt notification, poke reload, and reset after missed pretimeout.
