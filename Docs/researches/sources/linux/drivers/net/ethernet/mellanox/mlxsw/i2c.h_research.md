# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/i2c.h

## Purpose
`i2c.h` declares the public registration shim for the `mlxsw` I2C transport. It lets higher-level drivers register an I2C driver while reusing the common `mlxsw_i2c` probe/remove implementation when I2C support is enabled.

## Important APIs/Data Structures
- `mlxsw_i2c_driver_register(struct i2c_driver *i2c_driver)` registers a caller-provided I2C driver after filling mlxsw probe/remove callbacks.
- `mlxsw_i2c_driver_unregister(struct i2c_driver *i2c_driver)` unregisters that driver.
- When `CONFIG_MLXSW_I2C` is disabled, inline stubs return `-ENODEV` for register and do nothing for unregister.

## Control Flow
The header has compile-time control flow through `IS_ENABLED(CONFIG_MLXSW_I2C)`. Enabled builds link to `i2c.c`; disabled builds compile callers while making registration fail cleanly.

## Dependencies
It includes Linux `i2c.h` for `struct i2c_driver`. It is consumed by `minimal.c` and any other mlxsw driver that wants to attach through I2C.

## Integration Points
This is the boundary between feature drivers and the bus transport. The minimal driver calls it during module init and exit so it can support I2C devices without owning transport-level probe logic.

## Risks
The disabled stub returns `-ENODEV`, so callers must unwind any earlier registration work. The enabled API mutates the supplied `i2c_driver` callbacks in `i2c.c`, so callers should not expect custom probe/remove logic to remain in place.

## Test/Build Signals
Build with `CONFIG_MLXSW_I2C=n` should still compile callers and fail registration gracefully. Build with it enabled should link exported registration symbols and allow I2C device IDs such as `mlxsw_minimal` to bind.
