# Research: sources/linux/drivers/iio/chemical/scd30_i2c.c

## Purpose
This file is the I2C transport adapter for the SCD30 core. It translates abstract SCD30 commands into Sensirion I2C command words, applies the per-word CRC8 framing, and hands the resulting command callback to `scd30_probe()`.

## Important APIs/Data Structures
`scd30_i2c_cmd_lookup_tbl[]` maps `enum scd30_cmd` to 16-bit I2C command opcodes. `scd30_i2c_command()` is the transport callback used by the core. `scd30_i2c_xfer()` performs send-then-receive transfers using `i2c_master_send()` and `i2c_master_recv()`. A module-local CRC8 table is populated with polynomial `0x31`.

## Control Flow
Probe verifies `I2C_FUNC_I2C`, initializes the CRC table, then calls `scd30_probe(&client->dev, client->irq, client->name, NULL, scd30_i2c_command)`. The command path emits a command word, optionally adds one argument and CRC, or expands expected response size to include CRC bytes. Responses are validated in 2-byte chunks and copied back without CRC bytes.

## Dependencies
It depends on I2C core APIs, Linux CRC8 helpers, unaligned big-endian accessors, `scd30.h`, and the exported SCD30 core namespace.

## Integration Points
The driver binds `sensirion,scd30`, uses `pm_sleep_ptr(&scd30_pm_ops)`, and imports `IIO_SCD30`. The IIO device registration and all userspace ABI are provided by the core file.

## Risks
The sensor does not support repeated-start transfers, so the code sends and receives in separate transactions; adapters or bus conditions that require atomic combined messages may behave differently. CRC validation failures are surfaced as `-EIO`. Command buffer sizing assumes the core never requests more than `SCD30_I2C_MAX_BUF_SIZE`.

## Test/Build Signals
Build should produce the I2C SCD30 module with an `IIO_SCD30` import. Runtime checks include successful probe at address `0x61`, firmware version reporting from the core, CRC-clean channel reads, and PM suspend/resume through the shared `scd30_pm_ops`.
