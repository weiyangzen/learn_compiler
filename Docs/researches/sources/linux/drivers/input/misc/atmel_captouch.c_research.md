# Research: sources/linux/drivers/input/misc/atmel_captouch.c

## Purpose
This file implements an I2C input driver for an Atmel ATmega-based capacitive touch button controller. It reads button state from a custom register protocol and reports key changes through the Linux input subsystem.

## Important APIs and Data Structures
`struct atmel_captouch_device` stores the I2C client, input device, button count, keycodes, previous button bitmap, and an aligned transfer buffer. `MAX_NUM_OF_BUTTONS` limits supported buttons to eight.

`atmel_read()` implements the custom read protocol: write register and length, then read back register, length-prefixed data and verify the returned register. `atmel_captouch_isr()` handles interrupt-driven state changes. `atmel_captouch_probe()` configures the input device from device tree.

## Control Flow
Probe checks adapter capabilities, allocates state, reads the initial `REG_KEY_STATE` bitmap, allocates an input device, enables optional autorepeat, reads the number of configured keys and keycode array from firmware, registers the input device, and requests a threaded IRQ.

On interrupt, the driver reads `REG_KEY_STATE`, XORs it with the previous bitmap, updates the cached state, reports only changed keys, and syncs the input device.

## Dependencies
The driver depends on I2C transfer support, OF properties, threaded IRQs, and input key handling. It matches `atmel,captouch` and I2C ID `atmel_captouch`.

## Integration Points
Device tree must supply a matching node and a keycode property. The code counts `linux,keymap` elements but reads from `linux,keycodes`, so board descriptions must match the driver's expected property names to avoid probe failure.

## Risks
The apparent mismatch between `of_property_count_u32_elems(node, "linux,keymap")` and reading `"linux,keycodes"` is a binding risk. If the count property is missing, the negative count is assigned to `u32 num_btn`, which can lead to a bad large count before the read fails. IRQ absence is not explicitly checked before requesting the IRQ.

## Test and Build Signals
Build requires I2C, OF, and input. Runtime tests should verify initial state read, keycode property parsing, interrupt-driven press/release transitions, autorepeat flag handling, maximum button clamping, and I2C protocol validation errors for mismatched register echoes.
