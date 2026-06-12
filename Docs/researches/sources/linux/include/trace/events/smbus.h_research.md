# Research: sources/linux/include/trace/events/smbus.h

## Purpose
This header defines SMBus transfer tracepoints for the I2C SMBus core. It records write/procedure-call payloads, read requests, successful read replies, and final transfer results.

## Important APIs/data structures
Generated APIs include `trace_smbus_write`, `trace_smbus_read`, `trace_smbus_reply`, and `trace_smbus_result`. The first three are conditional trace events that split request/reply phases based on `read_write`, `I2C_SMBUS_WRITE`, `I2C_SMBUS_PROC_CALL`, and `I2C_SMBUS_BLOCK_PROC_CALL`.

Payload fields include adapter number, address, flags, command, protocol, read/write direction, result, length, and a fixed byte buffer of `I2C_SMBUS_BLOCK_MAX + 2`. Protocol values are printed symbolically for QUICK, BYTE, BYTE_DATA, WORD_DATA, PROC_CALL, BLOCK_DATA, I2C_BLOCK_BROKEN, BLOCK_PROC_CALL, and I2C_BLOCK_DATA.

## Control flow
`i2c_smbus_xfer()` style code emits a write trace when outgoing data is present, a read trace for read requests, a reply trace for successful read data, and a result trace at completion. The write/reply events compute copy length from the SMBus protocol and copy the relevant bytes from `union i2c_smbus_data`.

## Dependencies
The header includes `<linux/i2c.h>` and `<linux/tracepoint.h>`. It depends on I2C SMBus protocol constants, `struct i2c_adapter`, and `union i2c_smbus_data` layout.

## Integration points
The events integrate with `drivers/i2c/i2c-core-smbus.c`, tracingfs, perf, and BPF. They are useful for correlating adapter/address/command/protocol with data bytes and transfer return status.

## Risks
Length calculation trusts `data->block[0]` for block protocols; callers must ensure the SMBus data buffer is valid and bounded. Traces can expose device register payloads. The conditional split between write/read/reply must stay aligned with SMBus core semantics.

## Test/build signals
Build signals include valid conditional tracepoint expansion and availability of I2C constants. Runtime signals include write traces for SMBus writes/procedure calls, read traces for read requests, reply traces only for nonnegative read results, and final result records for each transfer.
