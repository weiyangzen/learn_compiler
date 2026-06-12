# Research: sources/linux/drivers/watchdog/realtek_otto_wdt.c

## Purpose
This watchdog-core driver supports Realtek Otto MIPS platform watchdogs. The hardware has two timeout phases: phase 1 raises an interrupt/pretimeout and phase 2 resets the system according to a configured reset mode.

## Important APIs/Data Structures
- `struct otto_wdt_ctrl` embeds `struct watchdog_device`, device pointer, MMIO base, clock rate in kHz, and phase-1 IRQ.
- Register definitions cover counter, interrupt, and control fields for enable, prescale, phase lengths, and reset mode.
- `otto_wdt_determine_timeouts()` converts requested timeout/pretimeout into prescaler and phase tick fields.
- `otto_wdt_phase1_isr()` clears phase-1 interrupt and calls `watchdog_notify_pretimeout()`.
- `otto_wdt_probe_reset_mode()` parses the `realtek,reset-mode` firmware property.

## Control Flow
Probe maps MMIO, clears old phase interrupts, writes a default control value, enables the clock, requests the named `phase1` IRQ, parses reset mode, initializes watchdog metadata, computes `max_hw_heartbeat_ms`, chooses a default timeout, initializes timeout from firmware, and registers the device. Starting and stopping only toggle the enable bit. Ping writes the counter ping bit. Timeout and pretimeout changes are routed through the same phase/prescale calculation. Restart disables the phase-1 IRQ, selects reset mode from reboot mode, programs the shortest enabled timeout, and delays long enough for reset.

## Dependencies
- Platform MMIO resource and a named `phase1` interrupt.
- Enabled input clock and accurate `clk_get_rate()`.
- Firmware compatibles for RTL8380/RTL8390/RTL9300/RTL9310.
- Optional string property `realtek,reset-mode` with `soc`, `cpu`, or `software`.

## Integration Points
The driver uses watchdog core, supports timeout and pretimeout, stops on reboot, and registers a restart handler with priority 128. The pretimeout signal is integrated through watchdog core notifications from the phase-1 ISR.

## Risks
- The hardware cannot disable pretimeout, so the driver clamps timeout/pretimeout into valid two-phase settings and may round user requests to actual tick intervals.
- Invalid or multiple `realtek,reset-mode` values fail probe.
- Clock rate directly affects tick duration and maximum timeout; a zero or wrong rate breaks configuration.
- Phase fields are one-based in hardware, so off-by-one behavior is carefully handled in `div_round_ticks()`.

## Test/Build Signals
Build requires watchdog core, clk, IRQ, OF/platform support, and bitfield helpers. Runtime tests should confirm timeout rounding, pretimeout notification, reset-mode parsing, restart mode selection, phase interrupt clearing, and behavior when clock/IRQ resources are missing.
