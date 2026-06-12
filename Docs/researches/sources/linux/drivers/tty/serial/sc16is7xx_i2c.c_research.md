# Research: sources/linux/drivers/tty/serial/sc16is7xx_i2c.c

## Purpose
`sc16is7xx_i2c.c` is the I2C transport wrapper for the SC16IS7xx common UART driver. It handles I2C device matching, per-channel regmap creation, and delegates all UART behavior to the common core.

## Important APIs/Data Structures
- `sc16is7xx_i2c_probe()` matches the device type and initializes `regmaps[SC16IS7XX_MAX_PORTS]`.
- `sc16is7xx_i2c_remove()` delegates cleanup to `sc16is7xx_remove()`.
- `sc16is7xx_i2c_id_table` maps I2C IDs to exported devtype objects.
- `struct i2c_driver sc16is7xx_i2c_driver` binds the probe/remove/id table and shared OF match table.

## Control Flow
- Probe obtains match data with `i2c_get_match_data()`, copies the shared regmap config, fills per-port regmap name/read/write masks, and calls `devm_regmap_init_i2c()` for each UART channel.
- After regmaps are prepared, probe calls `sc16is7xx_probe(&i2c->dev, devtype, regmaps, i2c->irq)`.
- Remove calls the common remove path; devm-managed regmaps are released by device management.
- `module_i2c_driver()` wires module init/exit.

## Dependencies
- Depends on Linux I2C, regmap, module, device matching, and the common `sc16is7xx.h` interface.
- Imports symbol namespace `SERIAL_NXP_SC16IS7XX`.

## Integration Points
- Shares `sc16is7xx_dt_ids` with the SPI wrapper and common core.
- I2C address flag masks select channel bits using `sc16is7xx_regmap_port_mask()`.
- IRQ is passed through from `i2c_client`; common code falls back to polling if no IRQ is supplied.

## Risks
- The probe loop does not immediately test each regmap pointer; common probe validates `IS_ERR()` for the active number of UARTs.
- Incorrect read/write flag masks would direct accesses to the wrong channel.
- Missing match data returns `-ENODEV`; all ID/OF table entries must carry valid devtype pointers.

## Test/Build Signals
- Build as the I2C interface module and verify namespace import resolves common symbols.
- Runtime signals include successful I2C regmap creation for each channel and common `ttySC*` registration via `sc16is7xx_probe()`.
