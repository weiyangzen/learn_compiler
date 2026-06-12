# Research: sources/linux/drivers/net/dsa/xrs700x/xrs700x_i2c.c

## Purpose

This file is the I2C transport frontend for the XRS700x DSA driver. It implements custom regmap read/write operations over the switch's I2C command format, initializes a no-cache 16-bit-value/32-bit-register regmap, binds OF-compatible chip data, and delegates switch lifecycle to the common XRS700x core.

## Important APIs/Data Structures

- `struct xrs700x_i2c_cmd` is the packed I2C command payload with a big-endian 32-bit register and big-endian 16-bit value.
- `xrs700x_i2c_reg_read()` sends `reg | 1` as a read command and receives a 16-bit value.
- `xrs700x_i2c_reg_write()` sends a register/value command in one I2C transfer.
- `xrs700x_i2c_regmap_config` defines 32-bit big-endian register formatting, 16-bit big-endian values, stride 2, no cache, and custom read/write callbacks.
- `xrs700x_i2c_probe()`, `xrs700x_i2c_remove()`, and `xrs700x_i2c_shutdown()` implement the I2C driver lifecycle.
- OF match entries map Arrow compatibles to the common chip info objects.

## Control Flow

- Probe allocates common switch state through `xrs700x_switch_alloc()`, initializes `priv->regmap` with `devm_regmap_init()` using the custom I2C callbacks, stores client data, and calls `xrs700x_switch_register()`.
- Core register reads/writes go through regmap, which calls the custom I2C read/write helpers with the device as context.
- Remove fetches the common private state from I2C client data and calls `xrs700x_switch_remove()`.
- Shutdown calls `xrs700x_switch_shutdown()` and clears client data.

## Dependencies

- Depends on Linux I2C, regmap, module, bit helpers, and OF device matching.
- Depends on `xrs700x.h` for common lifecycle helpers and chip info objects.
- Includes `xrs700x_reg.h` for register-level constants used by the common core through the same build unit family.

## Integration Points

- Kconfig `NET_DSA_XRS700X_I2C` builds this frontend and selects the common XRS700x core.
- Device tree compatibles `arrow,xrs7003e`, `arrow,xrs7003f`, `arrow,xrs7004e`, and `arrow,xrs7004f` provide match data consumed by core detection.
- The common core is transport-agnostic once `priv->regmap` is initialized.

## Risks

- Read commands require setting bit 0 of the 32-bit register (`reg | 1`); omitting it would turn reads into invalid accesses.
- I2C helpers only treat negative return values as errors and do not verify short transfers, so partial transfers could be missed.
- `max_register = 0` with custom callbacks means normal regmap range checking is effectively not used; correctness relies on callers and hardware.
- Endianness is explicitly big-endian for both register and value fields; changing it would break all access.

## Test/Build Signals

- Build signal: this module requires I2C, regmap, and exported symbols from `xrs700x.o`.
- Probe signal: regmap initialization should succeed before `xrs700x_switch_register()` reads `XRS_DEV_ID0`.
- I2C signal: failed `i2c_master_send()` or `i2c_master_recv()` should log the negative errno and abort the register operation.
- Runtime signal: remove and shutdown should call common DSA cleanup paths exactly once when client data is present.

