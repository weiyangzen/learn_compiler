# Research: sources/linux/drivers/input/joystick/adafruit-seesaw.c

## Purpose

`adafruit-seesaw.c` is an I2C input driver for the Adafruit Mini I2C Gamepad using Seesaw firmware. It resets and configures the device, polls joystick axes and buttons, and reports them through the input subsystem.

## Important APIs/Data Structures

- `struct seesaw_gamepad` stores the input device, I2C client, and previous button state.
- `struct seesaw_data` holds sampled X/Y ADC values and GPIO button bits.
- `seesaw_buttons_new[]` maps Seesaw button bit positions to Linux gamepad keycodes through sparse keymap.
- `seesaw_register_read()`, `seesaw_register_write_u8()`, and `seesaw_register_write_u32()` implement Seesaw register I2C transfers.
- `seesaw_poll()` samples hardware and reports input events.
- `seesaw_driver` is an `i2c_driver` with I2C and OF match tables.

## Control Flow

Probe software-resets the Seesaw device, waits for reset completion, allocates managed private state, reads the hardware id for debug, configures button GPIO pins as inputs with pull-ups, and sets the GPIO output state high. It then allocates a managed input device, sets bus/name/phys/open fields, configures `ABS_X` and `ABS_Y`, installs the sparse keymap, sets up input polling, applies a default 16 ms interval with 8-32 ms bounds, and registers the input device.

On open, the cached button state is reset. Each poll reads GPIO bulk state and both ADC channels. X is inverted because hardware left/right orientation is opposite the kernel axis convention. The poller reports X/Y axes, computes changed button bits, reports only changed keys through `sparse_keymap_report_event()`, and calls `input_sync()`.

## Dependencies

The driver depends on I2C core APIs, input core, input polling helper, sparse keymap, endian/unaligned helpers, delays, device-managed allocation, and OF/I2C module matching.

## Integration Points

The input polling helper starts and stops sampling based on input open/close lifecycle. Sparse keymap handles button code translation. Evdev and joydev can consume the registered gamepad events. Device tree matching uses `adafruit,seesaw-gamepad`; I2C matching uses `seesaw-gamepad`.

## Risks

There is no interrupt support, so responsiveness and bus traffic depend on poll interval. I2C transfer helpers treat any nonnegative `i2c_transfer()` return as success rather than checking exact message count, which may deserve review. Button state is inverted from pull-up GPIO reads, so mask handling must stay correct. Hardware reset during probe may disrupt shared Seesaw functions if the chip is multi-function.

## Test/Build Signals

Build signals include `CONFIG_JOYSTICK_SEESAW`, `CONFIG_I2C`, and `CONFIG_INPUT_SPARSEKMAP`. Runtime signals include successful I2C/OF match, reset and hardware-id read, `ABS_X/ABS_Y` events every poll, mapped BTN_SOUTH/EAST/NORTH/WEST/START/SELECT changes, sysfs poll interval bounds, and rate-limited errors on I2C read failures.
