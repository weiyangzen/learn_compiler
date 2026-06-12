# Research: sources/linux/drivers/input/keyboard/dlink-dir685-touchkeys.c

## Purpose
This one-off I2C driver supports the D-Link DIR-685 router touchkey board based on a Cypress CY8C214 MCU. It registers a fixed set of front-panel touch keys, sets brightness to maximum, and reports key bit changes from six-byte I2C messages.

## Important APIs/Data Structures
- `struct dir685_touchkeys`: device/client/input pointers, cached current key bitmap, and seven fixed keycodes.
- `dir685_tk_irq_thread()`: reads six bytes over I2C, interprets the final big-endian 16-bit field as key bits, reports changed bits, caches state, and syncs.
- Fixed key map: up, down, left, right, enter, WPS, and one reserved/unused slot.

## Control Flow
Probe allocates state and input device, initializes the fixed keycode table and input bitmaps, registers input, sends a two-byte brightness command `{0xa7, 0x40}`, verifies an IRQ exists, and requests a threaded IRQ. The IRQ thread handles all event reporting.

## Dependencies
- I2C, input, threaded IRQ, bit operations, and OF/I2C matching.
- I2C ID `dir685tk` and OF compatible `dlink,dir685-touchkeys`.

## Integration Points
- Registers I2C driver `dlink-dir685-touchkeys`.
- Exposes input device `D-Link DIR-685 touchkeys` with fixed router-panel semantics.

## Risks
- The protocol is device-specific and only uses bytes 4-5 of the six-byte message; firmware changes would need driver changes.
- A short I2C read is logged and ignored, leaving cached key state unchanged.
- The brightness command warning is non-fatal, so input may work with unconfigured backlight.

## Test/Build Signals
- Build requires I2C, input, and IRQ support.
- Runtime signals include successful input registration, max-brightness I2C write, IRQ delivery, and correct changed-bit press/release reporting for the six active keys.
