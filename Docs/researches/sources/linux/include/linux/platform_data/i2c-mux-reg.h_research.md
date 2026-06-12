# Research: sources/linux/include/linux/platform_data/i2c-mux-reg.h

## Purpose
This header defines platform data for an I2C mux controlled by a single memory-mapped register. It describes register address/size, endian behavior, write-only handling, mux values, and optional idle value.

## Important APIs/data structures
- `struct i2c_mux_reg_platform_data` contains parent adapter number, base child bus number, channel values/count, little-endian flag, write-only flag, idle value and `idle_in_use`, register virtual address, and register size.

## Control flow
The mux driver creates child adapters for the value array. To select a channel it writes the value to the mapped register using the declared size/endian behavior, optionally avoiding reads on write-only hardware, and writes an idle value when configured.

## Dependencies
The header uses `void __iomem *` and `resource_size_t`, so including code must provide I/O memory and resource type declarations.

## Integration points
Memory-mapped mux control hardware, I2C mux core, board setup, and downstream I2C devices integrate through this platform data.

## Risks
Register size, endian mode, and write-only behavior must match hardware exactly. A stale or invalid `__iomem` mapping can crash on access. Static `base_nr` choices can conflict with other I2C adapters.

## Test/build signals
Build signals include i2c-mux-reg driver compilation with I/O memory types. Runtime checks should verify channel switching by reading downstream devices on each child bus and observing idle register programming when enabled.
