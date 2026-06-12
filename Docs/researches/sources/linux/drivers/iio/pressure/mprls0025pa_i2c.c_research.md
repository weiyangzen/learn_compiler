# Research: sources/linux/drivers/iio/pressure/mprls0025pa_i2c.c

## Purpose
This file implements the I2C transport for Honeywell MPRLS0025PA-family pressure sensors and delegates common IIO behavior to `mpr_common_probe()`.

## Important APIs/Data Structures
`mpr_i2c_ops` supplies `mpr_i2c_read()` and `mpr_i2c_write()` to the shared core. Reads use `i2c_master_recv()` into `data->rx_buf`; writes send `MPR_PKT_SYNC_LEN` bytes from `data->tx_buf` after placing the command in byte 0.

## Control Flow
Probe checks I2C adapter functionality, then calls `mpr_common_probe(&client->dev, &mpr_i2c_ops, client->irq)`. During a core conversion, the write callback sends the sync command and the read callback fetches the fixed response length, validating exact transfer counts.

## Dependencies
The file depends on the I2C core, module/device table helpers, and `mprls0025pa.h` for command sizes, buffers, and the common probe API.

## Integration Points
It binds to OF compatible `honeywell,mprls0025pa` and I2C id `mprls0025pa`. It imports namespace `IIO_HONEYWELL_MPRLS0025PA`; the IRQ from the I2C client is passed to the core as the optional end-of-conversion signal.

## Risks
The functionality check asks for `I2C_FUNC_SMBUS_READ_BYTE` even though the implementation uses raw master send/recv calls, so adapter capability assumptions deserve attention. Short reads and writes are surfaced as `-EIO`.

## Test/Build Signals
Build the I2C wrapper with the MPR core. Runtime tests should validate probe with and without `client->irq`, property parsing in the core, exact-length I2C response handling, and raw pressure reads.

