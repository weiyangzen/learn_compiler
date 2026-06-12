# Research: sources/linux/drivers/i2c/muxes/i2c-mux-mlxcpld.c

## Purpose

This platform driver controls Mellanox/NVIDIA CPLD-based I2C mux logic. It writes a CPLD register through a parent I2C client to select downstream channels and registers virtual adapters for those channels.

## Important APIs/Data Structures

- `struct mlxcpld_mux` stores the last selected value, parent I2C client, and copied platform data.
- `struct mlxcpld_mux_plat_data` supplies register size, select register address, channel IDs, adapter count, and optional completion callback.
- `mlxcpld_mux_reg_write` writes the selection register using unlocked SMBus byte-data or raw I2C transfer depending on register-address size.
- `mlxcpld_mux_select_chan` avoids redundant writes using `last_val`.
- `mlxcpld_mux_deselect` writes zero and clears `last_val`.

## Control Flow

- Probe requires platform data and obtains the parent I2C client from the platform device's parent.
- It validates register size and parent adapter functionality: SMBus byte-data for one-byte registers or I2C transfers for two-byte registers.
- The driver allocates a mux core, stores copied platform data, initializes `last_val` to force first selection, and adds adapters for each platform channel ID.
- After all channel adapters are registered, an optional completion callback reports the parent and adapter array to the caller.
- Remove deletes all mux adapters.

## Dependencies

- Platform data from `linux/platform_data/mlxcpld.h`.
- Parent device must be an I2C client with an adapter supporting the required transfer primitive.
- Generic I2C mux core and unlocked I2C/SMBus transfer helpers.

## Integration Points

- Typically instantiated by a board/CPLD parent driver that supplies platform data and may consume the completion notification.
- Downstream I2C clients attach to adapters created for `pdata->chan_ids`.
- The select/deselect operations run under mux-core transfer locking, so unlocked transfers avoid recursive adapter locking.

## Risks

- No OF parsing is present; missing or malformed platform data prevents operation.
- Register-size handling supports only one- and two-byte select-register addresses.
- Cached `last_val` assumes no external agent changes the CPLD mux register.
- Deselect writes zero; platform data must define zero as safe for the CPLD implementation.

## Test/Build Signals

- Build signal: enabled by `CONFIG_I2C_MUX_MLXCPLD`.
- Probe signal: all configured channel IDs produce adapters, and optional completion callback fires.
- Runtime signal: selecting a channel writes the expected CPLD value and repeated same-channel transfers avoid extra writes.
- Negative signal: unsupported register size, missing functionality, or adapter-add failure aborts probe.
