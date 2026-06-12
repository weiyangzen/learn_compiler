# Research: sources/linux/drivers/leds/simatic/simatic-ipc-leds-gpio-core.c

## Purpose
This shared core registers a generic `leds-gpio` platform device for SIMATIC IPC GPIO LED variants and manages the GPIO lookup tables supplied by board-specific wrappers.

## Important APIs/Data Structures
`simatic_ipc_gpio_leds` declares six named `struct gpio_led` entries, and `simatic_ipc_gpio_leds_pdata` passes them to the `leds-gpio` driver. The exported APIs are `simatic_ipc_leds_gpio_probe()` and `simatic_ipc_leds_gpio_remove()`. A single static `simatic_leds_pdev` tracks the registered `leds-gpio` platform device.

## Control Flow
Probe validates `pdev->dev.platform_data->devmode` against supported SIMATIC IPC GPIO models, adds the primary lookup table, registers the `leds-gpio` platform device, and, if an extra table is supplied, binds it to the current device name and briefly requests indexes 6 and 7 as output-low lines. On error it calls the remove helper. Remove deletes the lookup tables and unregisters the `leds-gpio` platform device.

## Dependencies
The file depends on platform data from `simatic-ipc-base.h`, GPIO machine lookup tables, GPIO consumer APIs, the LED GPIO platform driver, and platform-device registration.

## Integration Points
Board wrappers provide pin-controller-specific lookup tables while this core provides common LED naming and `leds-gpio` platform-device creation. The exported symbols are consumed by Apollo Lake, Elkhart Lake, and F7188x modules.

## Risks
The static `simatic_leds_pdev` assumes one active SIMATIC GPIO LED device at a time. `simatic_ipc_leds_gpio_remove()` unconditionally calls `gpiod_remove_lookup_table(table_extra)`, so callers must pass either a valid extra table or rely on the GPIO lookup API accepting NULL. Extra GPIO requests are used only for side effects and are immediately released, so failures there abort the whole LED registration.

## Test/Build Signals
Build signal is successful export resolution for wrapper modules. Runtime signals include supported `devmode`, successful `platform_device_register_resndata("leds-gpio")`, and creation of six LED class devices named red/green status 1 through 3.
