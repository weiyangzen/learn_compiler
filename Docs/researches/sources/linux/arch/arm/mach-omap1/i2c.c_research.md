# Research: sources/linux/arch/arm/mach-omap1/i2c.c

## Purpose
Shared OMAP1 I2C bus-registration helper. It converts board-level requests into `omap_i2c` platform devices, applies the fixed OMAP1 pin mux, and supports a command-line override for bus clock rates.

## Important APIs/Data Structures
- `omap_i2c_add_bus()`: low-level helper that allocates resources and fills `omap_i2c_bus_platform_data`.
- `omap_register_i2c_bus()`: board-facing entry point that also publishes static `i2c_board_info`.
- `i2c_pdata[]`: cached per-bus platform-data array used by both board init and command-line registration.
- `omap_i2c_bus_setup()` and `__setup("i2c_bus=", ...)`: parser for `i2c_bus=bus_id,clkrate`.

## Control Flow
- Board code calls `omap_register_i2c_bus()`, which optionally registers board-info records, stores/normalizes the clock rate, and then delegates to `omap_i2c_add_bus()`.
- `omap_i2c_add_bus()` applies `I2C_SDA`/`I2C_SCL` muxing, fills MEM/IRQ resources for bus 1, marks the controller as OMAP1 IP version 1 with no FIFO and 16-bit data registers, and registers the platform device.
- `omap_i2c_cmdline()` runs as a `subsys_initcall` to register buses requested only from the kernel command line.

## Dependencies
- Depends on `mux.h`, `soc.h`, and `i2c.h`.
- Board files in this subset call it directly for PMICs, codec buses, and simple board-info publication.

## Integration Points
- Provides a single path for both static board registration and command-line created buses.
- Exposes OMAP1-specific controller quirks to the generic OMAP I2C driver through `omap_i2c_bus_platform_data`.

## Risks
- Only bus IDs up to 1 are accepted in `omap_i2c_add_bus()`, while the command-line cache allows up to four controller slots; that mismatch is intentional for reuse but easy to misread.
- Pin mux is unconditional and board-global, so a conflicting mux choice elsewhere could break I2C very early.

## Test/Build Signals
- Build signals include successful `subsys_initcall` registration and clean compilation of the `__setup` parser.
- Runtime signals are visible `omap_i2c` platform-device creation, correct bus speed selection, and successful population of board I2C children.
