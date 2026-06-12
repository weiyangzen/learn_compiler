# Research: sources/linux/drivers/input/misc/gpio-beeper.c

## Purpose
`gpio-beeper.c` is a generic platform driver that maps `EV_SND/SND_BELL` input events to a GPIO output. It provides a simple beeper controlled by the input sound event interface.

## Important APIs/Data Structures
`struct gpio_beeper` contains a work item, GPIO descriptor, and boolean `beeping` state. The driver uses `devm_gpiod_get()`, `gpiod_set_value_cansleep()`, `devm_input_allocate_device()`, `input_set_capability()`, and an input `event` callback.

## Control Flow
Probe allocates state, acquires the unnamed GPIO as `GPIOD_OUT_LOW`, creates an input device, initializes work, sets bus/vendor/product IDs, assigns `gpio_beeper_event()` and `gpio_beeper_close()`, enables `SND_BELL`, and registers input.

When userspace sends an input sound event, `gpio_beeper_event()` rejects unsupported types/codes and negative values, stores whether beeping should be active, and schedules work. `gpio_beeper_work()` applies the GPIO value. Close cancels pending work and forces the GPIO low.

## Dependencies
Dependencies include platform devices, GPIO consumer API, input core, workqueues, and optional OF matching.

## Integration Points
The platform driver name is `gpio-beeper`, and OF compatible is `gpio-beeper`. The single GPIO is acquired with no connection ID, so the firmware GPIO property must match standard unnamed GPIO lookup conventions.

## Risks
Only `SND_BELL` is supported; tone frequency/duration are not handled. Nonzero values are treated as on, with no auto-timeout. Because GPIO updates run in workqueue context, event-to-output latency depends on scheduler timing.

## Test/Build Signals
Build requires GPIO consumer and input sound-event support. Runtime validation can use evdev/input tools to emit `SND_BELL` and observe GPIO assertion/deassertion, plus close-path testing to ensure the beeper turns off when the input device closes.
