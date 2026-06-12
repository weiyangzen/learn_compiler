# Research: sources/linux/drivers/input/mouse/gpio_mouse.c

## Purpose

`gpio_mouse.c` is a platform driver that simulates a relative mouse from GPIO lines. Direction GPIOs produce `REL_X`/`REL_Y` deltas, optional button GPIOs produce mouse button events, and an input polling timer scans the lines at a configured interval.

## Important APIs/Data Structures

- `struct gpio_mouse` stores scan interval and GPIO descriptors for up/down/left/right plus optional left/middle/right buttons.
- `gpio_mouse_probe()` allocates state, reads device properties, obtains GPIOs, configures an input device, enables polling, and registers it.
- `gpio_mouse_scan()` is the input polling callback that reads GPIO values and emits input events.
- Platform binding uses `gpio_mouse_of_match` with compatible `"gpio-mouse"` and `module_platform_driver()`.

## Control Flow

Probe reads `scan-interval-ms`, defaulting to 50 ms on missing/invalid values. It requires four direction GPIOs and optionally binds three button GPIOs. The input device is configured as `BUS_HOST` with relative axes and any present buttons. `input_setup_polling()` connects `gpio_mouse_scan()`, and `input_set_poll_interval()` controls scan cadence. During each scan, button states are reported first, then X is computed as right minus left and Y as down minus up, followed by `input_sync()`.

## Dependencies

The file depends on the platform bus, input core polling support, GPIO descriptor consumer API, firmware property API, OF matching, and devm-managed allocation/resource cleanup.

## Integration Points

Device tree or platform firmware supplies the compatible string and named GPIOs (`up`, `down`, `left`, `right`, optional `button-left`, `button-middle`, `button-right`). The input subsystem owns polling/open-close lifecycle after registration. Hotplug/coldplug support is advertised via `MODULE_ALIAS("platform:gpio_mouse")`.

## Risks

GPIO polarity and debounce are delegated to GPIO descriptors/firmware; wrong polarity in board data reverses movement or buttons. The movement model emits only -1/0/1 per scan per axis, so scan interval directly affects pointer speed. Missing required direction GPIOs fail probe. The debug message labels absent buttons as strings, which is useful but not a functional guard.

## Test/Build Signals

Build requires GPIO consumer and input polling support. Runtime signals include a warning for invalid scan time, probe errors from missing GPIOs, and input events visible through evtest/libinput. Device tree binding validation should check named GPIO properties and `scan-interval-ms`.
