# Research: sources/linux/drivers/watchdog/ftwdt010_wdt.c

## Purpose
This file implements the Faraday Technology FTWDT010 watchdog driver, also used by Cortina Gemini. It supports optional pretimeout interrupts and watchdog restart.

## Important APIs/data structures
`struct ftwdt010_wdt` contains the embedded watchdog device, device pointer, MMIO base, and `has_irq` flag. Register definitions cover counter, load, restart, and control registers. `ftwdt010_enable` centralizes load, restart, control-mode, interrupt, reset, and enable sequencing.

## Control flow
Probe allocates state, maps MMIO, sets watchdog limits from the fixed 5 MHz watchdog clock, initializes a default 13-second timeout, disables bootloader-enabled hardware, optionally requests an IRQ, registers the watchdog, and stores driver data. Start enables the watchdog with IRQ mode if available. Stop clears the control register. Ping writes the restart magic. Set_timeout updates core state and restarts if active. Restart enables the watchdog with timeout zero and reset-only mode. Suspend clears enable; resume re-enables only if watchdog core marks it active.

## Dependencies
The driver depends on platform resources, OF compatibles `faraday,ftwdt010` and `cortina,gemini-watchdog`, MMIO, IRQs, watchdog core, and PM helpers.

## Integration points
Pretimeout notification is delivered through `watchdog_notify_pretimeout` when an IRQ exists, though the watchdog info does not advertise `WDIOF_PRETIMEOUT`. Restart is supplied through watchdog core `.restart`.

## Risks
The hardware clock is assumed fixed at 5 MHz. Probe disables a bootloader-enabled watchdog instead of handing it off. Resume simply sets the enable bit and relies on prior register state.

## Test/build signals
Build requires OF/platform watchdog support. Runtime testing should cover optional IRQ and no-IRQ modes, bootloader-enabled disable path, suspend/resume active state, restart behavior, and max timeout calculation.
