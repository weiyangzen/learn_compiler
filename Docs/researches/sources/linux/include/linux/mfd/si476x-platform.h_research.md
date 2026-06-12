# Research: sources/linux/include/linux/mfd/si476x-platform.h

## Purpose
This header defines SI476x platform configuration for I2C addresses, pin muxing, power-up command arguments, and board data.

## Important APIs and Data Structures
The dominant symbol family is `SI476X_ICIN` across 258 lines. Representative macros/constants: `SI476X_I2C_ADDR_1`, `SI476X_I2C_ADDR_2`, `SI476X_I2C_ADDR_3`, `SI476X_I2C_ADDR_4`. Enums and enum-style groups: `si476x_iqclk_config`, `si476x_iqfs_config`, `si476x_iout_config`, `si476x_qout_config`, `si476x_dclk_config`, `si476x_dfs_config`, `si476x_dout_config`, `si476x_xout_config`, `si476x_icin_config`, `si476x_icip_config`, and 13 more. Representative enum values: `SI476X_IQCLK_NOOP`, `SI476X_IQCLK_TRISTATE`, `SI476X_IQCLK_IQ`, `SI476X_IQFS_NOOP`, `SI476X_IQFS_TRISTATE`, `SI476X_IQFS_IQ`, `SI476X_IOUT_NOOP`, `SI476X_IOUT_TRISTATE`, `SI476X_IOUT_OUTPUT`, `SI476X_QOUT_NOOP`, `SI476X_QOUT_TRISTATE`, `SI476X_QOUT_OUTPUT`, and 68 more. Defined structs: `si476x_pinmux`, `si476x_power_up_args`, `si476x_platform_data`.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types.

## Integration Points
Integration points include the SI476x I2C core, MFD radio/codec cells, V4L2 radio interfaces, RDS FIFO/report handling, GPIO reset, regulators, and board pinmux/power-up data.

## Risks
The header exposes a large hardware contract; off-by-one enum use, wrong variant tables, or stale register offsets can silently target the wrong hardware field. Command serialization, power-state tracking, and report packing must match the chip firmware revision; otherwise radio operations can hang or decode stale data.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; radio command tests validate power-up, tune/seek completion, and report decoding.
