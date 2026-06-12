# Research: sources/linux/drivers/input/touchscreen/hynitron-cst816x.c

## Purpose
`hynitron-cst816x.c` is an I2C driver for Hynitron CST816x-series single-touch controllers with optional gesture key reporting.

## Important APIs/Data Structures
`struct cst816x_touch` contains gesture, active state, and packed big-endian X/Y fields. `struct cst816x_priv` stores client, optional reset GPIO, input device, and up to five gesture keycodes. Main functions are `cst816x_probe()`, `cst816x_parse_keycodes()`, `cst816x_i2c_read_register()`, `cst816x_process_touch()`, `cst816x_register_input()`, and `cst816x_irq_cb()`.

## Control Flow
Probe allocates state, obtains optional reset GPIO, resets if present, parses optional `linux,keycodes`, registers a BUS_I2C input device with ABS_X/ABS_Y and `BTN_TOUCH`, then requests a threaded IRQ. IRQ reads one touch record from register `0x01`, masks 12-bit coordinates, reports X/Y, maps nonzero gesture IDs to keycode indices, reports `BTN_TOUCH`, and syncs input.

## Dependencies
It depends on I2C, optional GPIO reset, input core, unaligned endian helpers, threaded IRQs, and generic device properties.

## Integration Points
The driver registers I2C ID `cst816s` and OF compatible `hynitron,cst816s`. Gesture key integration is through the standard `linux,keycodes` property and normal input key capabilities.

## Risks
Gesture mapping returns an index derived from gesture value; unknown/long-press gestures map to the last slot, so missing keycodes can lead to reserved or zero key reporting. The input ranges are hard-coded to 0..240 rather than parsed from touchscreen properties. `cst816x_probe()` warns on key parsing errors but continues.

## Test/Build Signals
`module_i2c_driver()` and I2C/OF tables are build/autoload signals. Runtime logs include I2C receive errors, reset GPIO request failures, input registration failures, and IRQ request failures.
