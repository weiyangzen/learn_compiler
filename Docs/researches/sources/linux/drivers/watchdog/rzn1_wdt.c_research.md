# Research: sources/linux/drivers/watchdog/rzn1_wdt.c

## Purpose
This driver supports the Renesas RZ/N1 watchdog. The hardware is a short 12-bit timer that can only have its reload/control register written once, so the driver relies on watchdog-core heartbeats to provide normal userspace timeouts.

## Important APIs/Data Structures
- `struct rzn1_watchdog` stores embedded `watchdog_device`, MMIO base, and clock rate in kHz.
- `max_heart_beat_ms()` computes the maximum hardware heartbeat from the 12-bit reload and prescaler.
- `compute_reload_value()` derives the reload field for a requested tick duration.
- `rzn1_wdt_start()` writes the one-shot control/reload configuration.
- `rzn1_wdt_irq()` emergency-restarts the system on watchdog interrupt.

## Control Flow
Probe maps MMIO, requests the watchdog IRQ, enables the clock, computes clock rate, initializes watchdog core metadata with nowayout status, caps `max_hw_heartbeat_ms` at one second, initializes a default logical timeout of 60 seconds, and registers. Start writes watchdog interrupt/reset behavior, enable, prescale, and reload into the retrigger register. Ping writes any value to retrigger. The IRQ handler logs a critical message and calls `emergency_restart()`.

## Dependencies
- OF compatible `renesas,rzn1-wdt`.
- MMIO resource, IRQ, and enabled clock.
- Watchdog core and emergency restart support.

## Integration Points
The driver uses watchdog core with `max_hw_heartbeat_ms` so the core can feed the hardware at sub-timeout intervals. It advertises set-timeout in `watchdog_info`, but ops do not include `.set_timeout`; logical timeout handling is delegated to core behavior around hardware heartbeat.

## Risks
- Reload/control can be written only once; any code path trying to reprogram after start would be invalid.
- Hardware maximum is under normal userspace timeout scale, so watchdog core automatic pinging is essential.
- The IRQ handler directly calls `emergency_restart()`, bypassing richer restart coordination.
- Clock-rate changes after start make the watchdog interval wrong, as noted in source comments.

## Test/Build Signals
Build requires clk, IRQ, OF/platform support, and watchdog core. Runtime tests should verify max hardware heartbeat calculation, watchdog-core feeding, one-time start programming, IRQ-driven emergency restart, and behavior if the clock rate is missing or zero.
