# Research: sources/linux/drivers/iio/chemical/sps30_serial.c

## Purpose
This file implements the SPS30 serial/serdev transport. It handles Sensirion serial frame construction, byte stuffing/unstuffing, checksum validation, asynchronous frame reception, and the `struct sps30_ops` implementation used by the SPS30 core.

## Important APIs/Data Structures
`struct sps30_serial_priv` stores a completion, decoded frame buffer, byte count, escape state, and done flag. `sps30_serial_prep_frame()` constructs escaped frames, `sps30_serial_receive_buf()` decodes incoming frames, and `sps30_serial_command()` validates responses and copies payloads. `sps30_serial_ops` maps serial commands to core operations.

## Control Flow
Probe allocates private state, registers serdev ops, opens the port, configures 115200 baud/no flow/no parity, and calls `sps30_probe()`. Each command sends an escaped frame delimited by `0x7e`, waits for a completed response frame, checks address/command/state/checksum, and returns payload length or error.

## Dependencies
It depends on serdev, completions, min/max helpers, IIO for `iio_priv()`, and `sps30.h`. It imports `IIO_SPS30`.

## Integration Points
The compatible is `sensirion,sps30`, and the IIO device name is `sps30`. The core consumes the transport through `sps30_serial_ops` for all measurement and maintenance commands.

## Risks
The serial timeout is only 20 ms for frame transactions, while measurement reads sleep one second before issuing the read. Empty measurement frames map to `-ETIMEDOUT`. Escaped unknown bytes decode to zero and only warn, so malformed frames can later fail checksum or structure validation.

## Test/Build Signals
Build should include serdev and resolve the SPS30 namespace. Runtime checks include successful device-info reads, decoded serial frames with checksum passing, PM measurements, cleaning-period operations, and correct behavior on partial/escaped frames.
