# Research: sources/linux/drivers/media/tuners/max2165_priv.h

## Purpose
Defines MAX2165 register addresses and private driver state.

## Important APIs/Data Structures
Register macros cover PLL divider, tracking filter, LNA, PLL config, shutdown, VCO, baseband, DC offset, ROM table, status, and autotune registers. `struct max2165_priv` stores public config, I2C adapter, cached frequency/bandwidth, and calibration values read from the ROM table.

## Control Flow
No executable flow is present. `max2165.c` uses the register macros in all I2C access helpers and fills the calibration fields during `max2165_read_rom_table`.

## Dependencies
Requires the public `struct max2165_config` from `max2165.h`.

## Integration Points
Private to `max2165.c`; it connects ROM-derived calibration values with later RF and bandwidth programming.

## Risks
Register definitions must match the silicon datasheet. Cached bandwidth state exists but must be kept synchronized by implementation code to make `get_bandwidth` trustworthy.

## Test/Build Signals
Compile coverage validates macro and struct use. Runtime init should populate calibration fields and use them in bandwidth/RF setup.
