# Research: sources/linux/drivers/extcon/extcon-gpio.c

## Purpose
This platform driver reports a single extcon state from a GPIO input. It is a simple GPIO-backed connector detector with IRQ-driven updates and optional resume recheck state in its private data.

## Important APIs and Data Structures
`struct gpio_extcon_data` contains the extcon device, delayed work, GPIO descriptor, extcon ID, debounce fields, and resume-check flag. The main APIs are `devm_gpiod_get()`, `gpiod_to_irq()`, `devm_extcon_dev_allocate()`, `devm_extcon_dev_register()`, `devm_delayed_work_autocancel()`, and `devm_request_any_context_irq()`.

## Control Flow
Probe allocates private data, obtains the `extcon` GPIO as input, converts it to an IRQ, chooses a rising or falling edge based on GPIO polarity, registers an extcon device, initializes managed delayed work, requests the IRQ, stores driver data, and performs initial detection. The IRQ queues delayed work; the work reads the GPIO and synchronously updates the configured extcon state.

## Dependencies
The file depends on GPIOLIB, extcon provider APIs, interrupts, workqueues, and devm helper APIs. Kconfig allows build under `GPIOLIB || COMPILE_TEST`.

## Integration Points
The driver binds as platform driver `extcon-gpio`. It expects firmware or platform setup to provide the `extcon` GPIO. It reports through the generic extcon class.

## Risks
`extcon_id`, `debounce`, and `check_on_resume` are never populated from firmware in this source; `extcon_id` remains zero after `devm_kzalloc()`, so practical use depends on missing platform-data support or later patches. IRQ flags watch only one edge based on active polarity, so transitions in the opposite direction may not interrupt on all GPIO controllers.

## Test and Build Signals
Build requires extcon and GPIO support. Runtime signals include successful GPIO-to-IRQ translation, initial extcon state publication, and state changes after toggling the GPIO input.
