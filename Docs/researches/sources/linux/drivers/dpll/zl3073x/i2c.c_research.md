# Research: sources/linux/drivers/dpll/zl3073x/i2c.c

## Purpose
This file is the I2C transport wrapper for the ZL3073x family. It binds matching devices, creates a regmap over I2C, allocates the shared device object, and hands control to common probe logic.

## Important APIs/Data Structures
The main function is `zl3073x_i2c_probe()`. The file also defines I2C device ID and OF match tables plus the `struct i2c_driver` instance exported through `module_i2c_driver()`.

## Control Flow
On probe, the driver allocates a `zl3073x_dev` via `zl3073x_devm_alloc()`, initializes `zldev->regmap` with `devm_regmap_init_i2c()`, and then calls `zl3073x_dev_probe()` for all remaining initialization. Removal is handled automatically by devm/devres and module framework teardown.

## Dependencies
It depends on exported core symbols from `core.c`, especially `zl3073x_regmap_config`, `zl3073x_devm_alloc()`, and `zl3073x_dev_probe()`. It also relies on the kernel I2C and regmap subsystems.

## Integration Points
This is one of two transport-specific entry points selected by Kconfig and Makefile. It shares all meaningful runtime code with the common core module.

## Risks
The file is intentionally thin. Risks are mostly around incorrect match tables or regmap initialization failure rather than driver logic.

## Test/Build Signals
Build success depends on `CONFIG_I2C` and the exported `"ZL3073X"` namespace. Runtime signals are successful I2C probe and delegation into core initialization.
