# Research: sources/linux/drivers/input/touchscreen/imagis.c

## Purpose
`imagis.c` is an I2C driver for Imagis IST30xx/IST303x capacitive touchscreen controllers. It verifies chip identity, manages two regulators, reports multitouch events, and optionally reports touch keys.

## Important APIs/Data Structures
`struct imagis_properties` captures per-chip command addresses, expected whoami value, protocol variant, and key support. `struct imagis_ts` stores client, selected properties, input device, touchscreen properties, regulators, and keycodes. Main functions are `imagis_probe()`, `imagis_i2c_read_reg()`, `imagis_interrupt()`, `imagis_init_input_dev()`, and input open/close power helpers.

## Control Flow
Probe allocates state, obtains match data, gets regulators, powers on, installs a power-off cleanup action, reads and validates chip ID, requests IRQ with `IRQF_NO_AUTOEN`, and registers input. Opening the input device powers on and enables IRQ; closing disables IRQ and powers off. IRQ reads the interrupt message, extracts finger count/status and key status, reads each finger coordinate register according to protocol A/B behavior, reports MT slots/area and keys, then syncs input.

## Dependencies
The driver uses I2C 32-bit big-endian register transactions, regulator bulk APIs, input MT, touchscreen properties, OF match data, IRQ threading, and property parsing for `linux,keycodes`.

## Integration Points
OF compatibles select IST3032C, IST3038, IST3038B, IST3038C, and IST3038H descriptors. Key-capable variants use configured keycodes or default to `KEY_APPSELECT` and `KEY_BACK`. Touchscreen size properties are required.

## Risks
Probe aborts if chip ID or touchscreen size properties are missing/invalid. I2C reads retry only a fixed number of times. Protocol variants differ in coordinate addressing, so wrong match data would misreport touches. Power is tied to input open state, affecting test setup.

## Test/Build Signals
`module_i2c_driver()` and OF device table are build/autoload signals. Runtime logs report regulator failures, chip ID mismatch, IRQ allocation failure, invalid finger counts, coordinate-read failures, and missing touchscreen dimensions.
