# Research: sources/linux/drivers/watchdog/npcm_wdt.c

## Purpose
This file implements the watchdog-core driver for Nuvoton WPCM450/NPCM750 watchdog timers. It maps requested timeouts to discrete hardware interval encodings, supports pretimeout interrupt notification, and provides a restart callback.

## Important APIs/data structures
`struct npcm_wdt` embeds `watchdog_device`, the watchdog control register address, and an optional clock. Register bit definitions describe enable, reset enable, IRQ enable, interrupt flag, reset counter, and interval selection fields. `npcm_wdt_ops` provides start, stop, ping, set-timeout, and restart.

## Control flow
Probe maps the single resource, obtains an optional clock, requires one IRQ, initializes watchdog limits and default timeout, rounds the timeout to a representable hardware value, restarts a running watchdog if needed, requests the IRQ, and registers the watchdog. Start enables the clock, chooses an interval encoding from timeout thresholds, enables reset, counter reset, watchdog, and IRQ bits, and writes the register. Ping sets the reset-counter bit. Stop writes zero and disables the clock. The IRQ handler calls `watchdog_notify_pretimeout()`. Restart enables the clock and writes a minimal reset-enabled watchdog sequence.

## Dependencies
The driver depends on OF compatibles `nuvoton,wpcm450-wdt` and `nuvoton,npcm750-wdt`, MMIO, optional clocks, IRQs, delays, and watchdog core.

## Integration points
The watchdog presents standard userspace operations and sends pretimeout events to the watchdog governor framework. Restart integration allows system restart through the watchdog hardware.

## Risks
Timeouts are rounded up/down to a discrete set from 1 to 2750 seconds; callers must read back the effective timeout. `clk_prepare_enable()` return values are ignored in start and restart. The IRQ is mandatory even though watchdog operation might otherwise be possible without pretimeout notification.

## Test/build signals
Build signals include OF, clock, IRQ, and watchdog dependencies. Runtime signals include timeout rounding, IRQ-driven pretimeout events, clock enable/disable balance on start/stop, detection and preservation of already-running hardware, and restart causing reset.
