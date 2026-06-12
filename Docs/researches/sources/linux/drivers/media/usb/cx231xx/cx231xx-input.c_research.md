# Research: sources/linux/drivers/media/usb/cx231xx/cx231xx-input.c

## Purpose

`cx231xx-input.c` is the IR input glue for cx231xx boards that use an external I2C IR microcontroller rather than only the chip's built-in IR support. It registers an `ir-kbd-i2c` client with board-specific keymap information and supplies a polling callback that converts raw one-byte IR commands into rc-core scancodes.

## Important APIs and Data Structures

- `get_key_isdbt()` is the `IR_i2c` key polling callback. It reads one byte from the IR I2C client, filters no-key state, bit-reverses the command, and returns a scancode.
- `cx231xx_ir_init()` allocates and initializes rc-core/I2C platform data, requests the `ir-kbd-i2c` module, and creates the I2C client.
- `cx231xx_ir_exit()` unregisters the I2C IR client and clears `dev->ir_i2c_client`.
- Important data structures are `struct cx231xx`, `struct IR_i2c`, `struct i2c_board_info`, `struct rc_dev`, and `dev->init_data`.

## Control Flow

Initialization exits with `-ENODEV` if the board entry has no `rc_map_name`. Otherwise it requests `ir-kbd-i2c`, clears the board info and init data, allocates an `RC_DRIVER_SCANCODE` device, sets the client type to `ir_video`, points platform data at `dev->init_data`, fills key polling and keymap fields, sets an 8-bit scancode mask and NEC-related protocol metadata, and creates a new I2C client at address `0x30` on the board-selected `ir_i2c_master` bus.

At polling time, `get_key_isdbt()` calls `i2c_master_recv()` for one byte. A read error is returned directly, a short read becomes `-EIO`, `0xff` means no key, and any other byte is bit-reversed with `bitrev8()` and reported as `RC_PROTO_OTHER` with toggle zero.

Shutdown simply unregisters the I2C client and nulls the stored pointer.

## Dependencies

The file depends on `cx231xx.h`, Linux allocation and bit-reversal helpers, rc-core structures, the `ir-kbd-i2c` module, and I2C adapter lookup through `cx231xx_get_i2c_adap()`.

## Integration Points

- Board descriptors provide `rc_map_name`, display `name`, and `ir_i2c_master`.
- The I2C adapter is supplied by `cx231xx-i2c.c`, and the external `ir-kbd-i2c` driver consumes the `IR_i2c` init data.
- The resulting input device is integrated into Linux rc-core using the board keymap and scancode mask configured here.

## Risks

- `cx231xx_ir_init()` does not check `i2c_new_client_device()` for an error pointer or null result before returning success, so later teardown may see a failed client creation depending on kernel API behavior.
- If client creation fails after `rc_allocate_device()`, this file does not explicitly release the allocated rc device; ownership expectations are delegated to the I2C client path.
- Protocol metadata is mixed: the callback returns `RC_PROTO_OTHER`, while init data uses `RC_PROTO_BIT_NEC` because only the command byte is available. Keymap consumers must account for that reduced scancode space.
- The IR address is fixed at `0x30`, so only boards matching that external controller design are covered.

## Test and Build Signals

- Build signal is successful compilation with rc-core, I2C, and `ir-kbd-i2c` support.
- Runtime probe should bind `ir-kbd-i2c` on the configured bus/address when `rc_map_name` is present.
- Functional testing should press keys, verify bit-reversed 8-bit scancodes match the board keymap, verify no-key `0xff` polling is quiet, and unload/remove the device without stale I2C clients.
