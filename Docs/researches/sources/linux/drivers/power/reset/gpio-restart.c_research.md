# Research: sources/linux/drivers/power/reset/gpio-restart.c

## Purpose
Implements a generic GPIO-based restart handler for boards whose reset line is controlled by a GPIO.

## Important APIs/Data Structures
`struct gpio_restart` stores the reset GPIO, priority, and active/inactive delays. Key functions are `gpio_restart_notify`, `gpio_restart_probe`, and `gpio_restart_driver` with OF compatible `gpio-restart`.

## Control Flow
Probe reads delay and priority properties, obtains the GPIO initially inactive, and registers a managed `SYS_OFF_MODE_RESTART` handler. The restart callback drives the GPIO active, waits, optionally deasserts and reasserts, then waits for hardware reset.

## Dependencies
Depends on OF, GPIO descriptors, delay helpers, platform devices, and the sys-off restart API.

## Integration Points
Selected by `POWER_RESET_GPIO_RESTART`; it exposes board reset lines to the generic reboot path.

## Risks
Incorrect polarity or delays can fail to reset hardware or produce too-short pulses. Priority must be chosen relative to SoC-specific restart handlers to avoid the wrong handler winning.

## Test/Build Signals
Build with OF and GPIO support. Tests should check DT parsing, GPIO waveform timing, sys-off priority, and full reboot on the target board.
