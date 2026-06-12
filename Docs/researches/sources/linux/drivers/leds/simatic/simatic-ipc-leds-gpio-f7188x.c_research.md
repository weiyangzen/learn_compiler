# Research: sources/linux/drivers/leds/simatic/simatic-ipc-leds-gpio-f7188x.c

## Purpose
This file selects Nuvoton/F7188x GPIO lookup tables for SIMATIC IPC GPIO LED boards and delegates common registration to the SIMATIC GPIO LED core.

## Important APIs/Data Structures
`struct simatic_ipc_led_tables` stores the selected primary and optional extra lookup tables. The file defines separate mappings for IPC227G, IPC227G extra lines, and BX-59A. The platform driver stores the selected table pair in driver data for remove-time cleanup.

## Control Flow
Probe reads SIMATIC platform data, allocates a table-selection structure, chooses mappings based on `devmode`, stores the selection with `platform_set_drvdata()`, and calls `simatic_ipc_leds_gpio_probe()`. Remove retrieves the stored selection and passes it to `simatic_ipc_leds_gpio_remove()`.

## Dependencies
It depends on SIMATIC IPC platform data, GPIO machine lookup tables, the `gpio_f7188x` provider, `leds-gpio`, and exported functions from `simatic-ipc-leds-gpio-core`.

## Integration Points
IPC227G maps six LEDs to `gpio-f7188x-2` pins 0 through 5 and two extra outputs to `gpio-f7188x-3` pins 6 and 7. BX-59A maps the six LEDs across `gpio-f7188x-2`, `gpio-f7188x-5`, and `gpio-f7188x-7`. The common core provides the actual LED platform data and model validation.

## Risks
The table selection is tied to `devmode`; unsupported devices return `-ENODEV`. Wrong chip instance names or GPIO bank numbering break LED resolution. Extra GPIOs are only present for IPC227G, so cleanup must match the selected table pair.

## Test/Build Signals
Build requires `CONFIG_LEDS_SIEMENS_SIMATIC_IPC_F7188X`. Runtime success includes successful binding after `gpio_f7188x`, creation of six `leds-gpio` LEDs, and no GPIO lookup failures for the selected SIMATIC model.
