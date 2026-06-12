# Research: sources/linux/include/linux/turris-omnia-mcu-interface.h

## Purpose
This header defines the command protocol constants and inline I2C command helpers for the Turris Omnia MCU interface.

## Important APIs/data structures
- Enums describe MCU commands, flashing commands, status bits, control bits, feature bits, extended status/control bits, interrupt bits, LED modes/states, poweroff modes, and USB over-current protection modes.
- `omnia_cmd_write_read()` is the transport primitive supplied elsewhere.
- Inline helpers wrap common operations: `omnia_cmd_write()`, `omnia_cmd_write_u8/u16/u32()`, `omnia_cmd_read()`, `omnia_compute_reply_length()`, `omnia_cmd_read_bits()`, `omnia_cmd_read_bit()`, and typed `omnia_cmd_read_u8/u16/u32()`.
- Bitfield macros such as `OMNIA_CMD_LED_MODE_LED()` and `OMNIA_CMD_LED_STATE_LED()` select per-LED fields.

## Control flow
Callers compose a command byte and optional payload, send it over I2C with `omnia_cmd_write_read()`, and decode little-endian replies or bitfields through inline helpers. Bit-read helpers compute the expected reply length from requested masks before extracting requested bits.

## Dependencies
The header includes bitfield, bitops, types, unaligned access, and byteorder helpers, and forward-declares `struct i2c_client`.

## Integration points
It integrates Turris Omnia board drivers, MCU GPIO/LED/watchdog/poweroff/firmware-update code, interrupt handling, and feature/status discovery over I2C.

## Risks
Command ids, bit masks, and reply lengths are hardware ABI. Wrong endian conversion or reply-length calculation can misread MCU state. Flashing and poweroff commands have high operational impact.

## Test/build signals
Signals include typed read/write helper compilation, I2C command success on Omnia hardware, feature/status bit decoding, LED control, interrupt status reads, and guarded firmware flashing/poweroff behavior.
