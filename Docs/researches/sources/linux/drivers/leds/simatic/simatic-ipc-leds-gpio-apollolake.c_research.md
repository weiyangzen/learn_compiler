# Research: sources/linux/drivers/leds/simatic/simatic-ipc-leds-gpio-apollolake.c

## Purpose
This file provides the Apollo Lake GPIO lookup-table wrapper for Siemens SIMATIC IPC GPIO LEDs, notably IPC127E-style devices.

## Important APIs/Data Structures
It defines `simatic_ipc_led_gpio_table` for six LED GPIOs on `apollolake-pinctrl.0` and `simatic_ipc_led_gpio_table_extra` for two extra control GPIOs. The platform driver uses `module_platform_driver()` and delegates probe/remove to the shared GPIO core.

## Control Flow
Probe calls `simatic_ipc_leds_gpio_probe()` with the primary and extra lookup tables. The shared helper validates platform data, registers a `leds-gpio` platform device, and optionally initializes the extra lines. Remove calls `simatic_ipc_leds_gpio_remove()` with the same tables.

## Dependencies
This wrapper depends on the SIMATIC IPC platform data, the GPIO lookup-table API, the Apollo Lake pinctrl provider, `leds-gpio`, and the shared `simatic-ipc-leds-gpio-core` module. The soft dependency names both the core and `platform:apollolake-pinctrl`.

## Integration Points
The lookup table maps `leds-gpio` LED indexes 0 through 5 to Apollo Lake GPIO pins 52, 53, 57, 58, 60, and 51. Extra indexes 6 and 7 are bound to the wrapper device name at runtime for `PM_BIOS_BOOT_N` and `PM_WDT_OUT`.

## Risks
The mapping is board-specific and depends on stable pinctrl device naming. Incorrect polarity or index assignment would produce inverted or wrong LED behavior. The extra table has `dev_id = NULL` until the shared core fills it, so direct use outside that path would be invalid.

## Test/Build Signals
Build requires `CONFIG_LEDS_SIEMENS_SIMATIC_IPC_APOLLOLAKE`. Runtime success is indicated by module load after the Apollo Lake pinctrl provider, successful `leds-gpio` registration, and six LED class devices with SIMATIC status names.
