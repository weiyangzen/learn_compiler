# Research: sources/linux/drivers/input/touchscreen/himax_hx852x.c

## Purpose
`himax_hx852x.c` is an I2C driver for Himax HX852x/HX852ES controllers. It reads panel configuration, powers the device only while the input device is open, reports multitouch events, and optionally reports touch keys.

## Important APIs/Data Structures
`struct hx852x` stores client, input device, touchscreen properties, reset GPIO, two regulators, maximum fingers, and keycodes. Packet structures include `hx852x_config`, `hx852x_coord`, and `hx852x_touch_info`. Important functions are `hx852x_probe()`, `hx852x_read_config()`, `hx852x_handle_events()`, `hx852x_input_open()`, and `hx852x_input_close()`.

## Control Flow
Probe validates required I2C/SMBus functionality, allocates input/state, obtains regulators and reset GPIO, requests IRQ with `IRQF_NO_AUTOEN`, reads config by powering on, starting/stopping sensing, switching SRAM test mode, and reading resolution/max fingers, then registers input. Opening the input device powers on, sends sleep-out and sense-on commands, and enables IRQ. Closing stops sensing, disables IRQ, and powers off. IRQ reads an event buffer sized from `max_fingers`, reports pressed finger bits and key bits, and syncs input.

## Dependencies
It depends on I2C and SMBus writes, regulators, GPIO reset, threaded IRQs, input multitouch, touchscreen properties, device properties for `linux,keycodes`, and endian/unaligned helpers.

## Integration Points
The OF match table supports `himax,hx852es`. The input device uses BUS_I2C, open/close power management, and optional keycodes supplied by firmware properties.

## Risks
Config reading temporarily enters test/SRAM mode and must always restore normal mode. Event packet layout is derived from firmware-reported max fingers, so invalid max-finger data is rejected. IRQ is disabled until the input device is opened; tests must account for input open state. A diagnostic message in keycount validation prints `hx->keycount` before assignment.

## Test/Build Signals
`module_i2c_driver()` and OF device table are build/autoload signals. Runtime logs cover missing I2C functionality, regulator/reset failures, unsupported max fingers, event-read failures, and input registration errors.
