# Research: sources/linux/drivers/i2c/muxes/i2c-mux-reg.c

## Purpose
This driver provides a platform/DT I2C mux controlled by writing a selected channel value into a memory-mapped register.

## Important APIs/Data Structures
- `struct regmux` wraps `struct i2c_mux_reg_platform_data`.
- `i2c_mux_reg_set()` writes an 8-, 16-, or 32-bit value with configured endianness and optionally reads back to flush posted writes.
- `i2c_mux_reg_select()` and `i2c_mux_reg_deselect()` are the I2C mux callbacks.
- `i2c_mux_reg_probe_dt()` parses `i2c-parent`, child `reg` values, endian flags, `write-only`, `idle-state`, and optional MMIO resource data.

## Control Flow
Probe allocates `regmux`, copies platform data or fills it from DT, gets the parent I2C adapter by adapter number, maps the register resource if not already provided, validates register width, allocates an `i2c_mux_core`, installs an idle deselect callback when configured, and adds one child adapter per configured value. Selecting a channel writes that child value to the register. Deselect writes the idle value only when `idle_in_use` is set. Remove deletes adapters and drops the parent reference.

## Dependencies
- I2C mux core and I2C adapter lookup.
- Platform data ABI from `linux/platform_data/i2c-mux-reg.h`.
- OF address/resource parsing and MMIO accessors (`iowrite*`, `ioread*`).

## Integration Points
- Supports both legacy platform data and device tree.
- Child DT nodes supply the register values associated with mux channels.
- The parent bus is selected by `i2c-parent`, while adapter numbering can be influenced by `base_nr`.

## Risks
- DT parsing ignores return values from child `reg` reads, so malformed children can leave uninitialized channel values.
- Register size must be exactly 1, 2, or 4 bytes.
- Endianness defaults to CPU endianness when DT does not specify `little-endian` or `big-endian`, which may be wrong for some hardware.
- Write-only mode skips readback flushing, so posted-write ordering depends on the interconnect.

## Test/Build Signals
- Build with the register-based I2C mux option and MMIO platform support.
- Probe should log the port count at debug level and expose one adapter per child value.
- Exercise select/deselect paths for all supported register widths, endian settings, and idle-state behavior.
