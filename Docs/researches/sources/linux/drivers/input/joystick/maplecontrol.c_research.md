# Research: sources/linux/drivers/input/joystick/maplecontrol.c

## Purpose
This Maple bus driver exposes Sega Dreamcast controllers as Linux input devices. It reads controller condition data from Maple callbacks and reports buttons, hats, triggers, and analog sticks.

## Important APIs/data structures
`struct dc_pad` links an input device with its `struct maple_device`. `keymap` is implicit through `btn_bit[]` and `abs_bit[]` in probe, based on Maple function data. `dc_pad_callback()` decodes the condition response buffer.

## Control flow
`probe_maple_controller()` allocates state/input, inspects the controller capability bitmask from `function_data[0]`, sets key/abs bits, configures ABS ranges, assigns open/close callbacks, registers input, and stores driver data. `dc_pad_open()` schedules periodic `maple_getcond_callback()` at `HZ/20`; close disables it. Each callback decodes buttons and reports ABS/key events.

## Dependencies
The file depends on the Dreamcast Maple bus, input core, endian helpers, timers through Maple polling, and platform data storage in the input device.

## Integration points
It registers a `maple_driver` for `MAPLE_FUNC_CONTROLLER` named `Dreamcast_controller`. The input device uses the Maple product name and `BUS_HOST`, with the Maple device as parent.

## Risks
`dc_pad_callback()` reports events but does not call `input_sync()`, so consumers may not receive timely event frames unless the Maple/input path syncs elsewhere. Hat ABS ranges are set with min `1` and max `-1`, which is unusual and may indicate reversed arguments. The callback assumes response buffer offsets are valid for controller condition data.

## Test/build signals
Build on Maple-capable configurations with input support. Runtime checks should verify probe capability mapping, callback scheduling on open/close, evdev synchronization behavior, trigger/stick ranges, and clean remove while callbacks are disabled.
