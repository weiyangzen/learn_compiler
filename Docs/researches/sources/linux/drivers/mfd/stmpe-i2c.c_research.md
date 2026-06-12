# Research: sources/linux/drivers/mfd/stmpe-i2c.c

## Purpose

This file is the I2C transport driver for STMPE MFD devices. It implements SMBus byte and block operations, maps OF/I2C IDs to STMPE part numbers, and delegates common initialization to `stmpe_probe()`.

## Important APIs/Data Structures

- `i2c_reg_read()`, `i2c_reg_write()`, `i2c_block_read()`, and `i2c_block_write()` are STMPE transport callbacks.
- `i2c_ci` is the `struct stmpe_client_info` instance passed to the core.
- `stmpe_of_match[]` maps compatible strings to `enum stmpe_partnum` values.
- `stmpe_i2c_id[]` provides legacy I2C matching.
- `stmpe_i2c_probe()` and `stmpe_i2c_remove()` bind and unbind the common core.

## Control Flow

Probe fills the global client-info structure with the I2C client, IRQ, device pointer, and I2C ID data. It prefers OF match data for the part number, falling back to I2C ID driver data if the DT node matched only by name. It then calls `stmpe_probe()`. Remove gets the core `struct stmpe` from device driver data and calls `stmpe_remove()`.

## Dependencies

The file depends on I2C SMBus byte and I2C block transactions, OF device matching, PM ops exported by the STMPE core, and the local `stmpe.h` transport/core interface.

## Integration Points

This transport supports STMPE610, 801, 811, 1600, 1601, 1801, 2401, and 2403 over I2C. It shares the common core's child-device, IRQ, regulator, and PM behavior through `stmpe_probe()` and `stmpe_dev_pm_ops`.

## Risks

`i2c_ci` is static and rewritten on each probe, so multiple concurrent STMPE I2C instances rely on the core copying or retaining stable per-device values safely. A DT node that lacks a compatible string can still bind by node name, but the driver only logs that compatible matching is preferred. SMBus block support is assumed by transport callbacks and errors propagate through the core.

## Test/Build Signals

Build signals include successful linking against `stmpe_probe()`, `stmpe_remove()`, and `stmpe_dev_pm_ops`. Runtime tests should verify part-number selection from OF and I2C IDs, byte/block read-write callbacks, IRQ propagation into the core, and clean remove for each supported variant.
