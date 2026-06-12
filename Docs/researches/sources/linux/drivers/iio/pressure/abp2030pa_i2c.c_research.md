# Research: sources/linux/drivers/iio/pressure/abp2030pa_i2c.c

## Purpose
This file implements the I2C transport wrapper for the Honeywell ABP2 common pressure sensor core. It provides bounded I2C read/write callbacks and delegates device setup to `abp2_common_probe()`.

## Important APIs/Data Structures
- `abp2_i2c_read()` receives sensor bytes into `data->rx_buf`.
- `abp2_i2c_write()` writes a command in `data->tx_buf[0]` with a requested packet length.
- `abp2_i2c_ops` binds those callbacks for the common core.
- Match tables support `honeywell,abp2030pa` and I2C ID `abp2030pa`.

## Control Flow
Probe verifies the adapter supports full I2C transactions, then calls `abp2_common_probe(&client->dev, &abp2_i2c_ops, client->irq)`. During measurements, the core invokes the wrapper callbacks, which enforce the maximum packet size and require exact byte counts from `i2c_master_send()`/`i2c_master_recv()`.

## Dependencies
- I2C core and full `I2C_FUNC_I2C` functionality.
- ABP2 common header/core and namespace `IIO_HONEYWELL_ABP2030PA`.
- Linux module/device table infrastructure.

## Integration Points
- Built by `CONFIG_ABP2030PA_I2C`, which selects the common `ABP2030PA` module.
- Uses the client IRQ as an optional end-of-conversion signal for the common core.
- Imports the common namespace with `MODULE_IMPORT_NS`.

## Risks
- Partial transfers are converted to `-EIO`, so adapters with unusual transfer behavior may fail reads.
- The `unused` command parameter in the read op reflects the bus-specific protocol; future common-core changes must preserve that contract.
- Same compatible string as SPI means board description must choose the correct bus node.

## Test/Build Signals
- Build requires `CONFIG_ABP2030PA_I2C`, `I2C`, and the common ABP2 object.
- Runtime signals include successful probe through `abp2_common_probe()`, exact 3-byte sync writes, exact 7-byte reads, and optional IRQ completion.
