# Research: sources/linux/drivers/hwmon/occ/p8_i2c.c

## Purpose
This file implements the POWER8 OCC transport over I2C for BMC systems. It writes commands into OCC SRAM through SCOM/OCB registers, triggers OCC attention, reads command responses, maps OCC statuses to Linux errors, and hands the result to the shared OCC hwmon core.

## Important APIs/data structures
- `struct p8_i2c_occ` embeds `struct occ` and stores the I2C client.
- `p8_i2c_occ_getscom()` and `p8_i2c_occ_putscom()` implement low-level 64-bit SCOM reads and writes over the P8 I2C slave protocol.
- `p8_i2c_occ_putscom_u32()` and `p8_i2c_occ_putscom_be()` format 32-bit and big-endian command fragments for SCOM writes.
- `p8_i2c_occ_send_cmd()` is the transport callback assigned to `occ->send_cmd`.
- `p8_i2c_occ_probe()` initializes OCC common fields including sample time, poll command data, and the callback before calling `occ_setup()`.

## Control flow
When common code sends a command, this transport sets the command SRAM address, writes the command through OCB data registers, triggers data attention, then loops reading the response SRAM until the OCC no longer reports command-in-progress or the timeout expires. It maps return statuses, checks response length, and fetches the remaining response in 8-byte chunks. Probe and remove delegate lifecycle to `occ_setup()` and `occ_shutdown()`.

## Dependencies
The file depends on I2C transfer/master-send APIs, FSI OCC response status definitions, jiffies, scheduler timeout helpers, unaligned/big-endian helpers, and `common.h`.

## Integration points
It binds an I2C driver with compatible `ibm,p8-occ-hwmon`. The transport is intentionally thin: it provides bus I/O and OCC protocol framing, while `common.c` handles sensor parsing, hwmon registration, and sysfs lifecycle.

## Risks
The P8 I2C slave requires shifted SCOM addresses and bus-endian data ordering; mistakes here corrupt command or response access. The command-in-progress loop uses interruptible sleep without explicit signal return propagation. Response length checking must happen before fetching the remaining data to avoid overrunning the common response buffer.

## Test/build signals
Build signals require I2C and common OCC symbols. Runtime signals include successful SCOM access to command/response SRAM addresses, poll responses completing before the one-second timeout, correct mapping of invalid/checksum/internal OCC statuses, response data length within buffer bounds, and dynamic hwmon attributes appearing after `occ_setup()`.
