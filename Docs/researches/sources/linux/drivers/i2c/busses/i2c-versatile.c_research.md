# Research: sources/linux/drivers/i2c/busses/i2c-versatile.c

## Purpose
`i2c-versatile.c` implements a bit-banged I2C adapter for ARM Versatile-compatible hardware with simple SCL/SDA set/clear/read registers.

## Important APIs/Data Structures
`struct i2c_versatile` contains the adapter, `i2c_algo_bit_data`, and MMIO base. `i2c_versatile_algo` defines callbacks for setting and reading SCL/SDA, with a 30 us delay and `HZ` timeout.

## Control Flow
Probe allocates state, maps the register resource, releases both lines high, fills adapter metadata, copies the static bit algorithm, attaches driver state to `algo.data`, sets the adapter number from `pdev->id`, and calls `i2c_bit_add_numbered_bus()`. Remove unregisters the adapter.

## Dependencies
The driver depends on platform resources, OF compatible `arm,versatile-i2c`, the I2C bit-banging algorithm, MMIO helpers, and early registration through `subsys_initcall()`.

## Integration Points
The platform driver binds as `versatile-i2c` and exposes a numbered I2C adapter. Device tree children can attach through `adap.dev.of_node`.

## Risks
There is no IRQ or hardware error reporting; all robustness is delegated to `i2c-algo-bit`. Fixed timing may not match all boards. Numbered bus registration can fail if bus numbers collide.

## Test/Build Signals
Build requires `CONFIG_I2C_ALGOBIT`. Runtime signals are mainly adapter registration success/failure and observable bit transitions on the MMIO control registers.
