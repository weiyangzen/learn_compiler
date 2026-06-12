# Research: sources/linux/drivers/spi/spi-slave-time.c

## Purpose
Implements a SPI slave protocol handler that returns the timestamp captured when the previous SPI message was queued. The response format is two big-endian 32-bit words: seconds since boot and microseconds remainder.

## Important APIs/data structures
`struct spi_slave_time_priv` stores the `spi_device`, termination completion, single transfer/message pair, and two-word big-endian response buffer. `spi_slave_time_submit()` captures `local_clock()`, formats the response, initializes the message, and submits it with `spi_async()`. `spi_slave_time_complete()` resubmits continuously unless the message failed.

## Control flow
Probe allocates private state, initializes the completion, sets the transfer TX buffer to the timestamp array, submits the first asynchronous message, and stores driver data. Every completion checks `msg.status`; on success it immediately captures a new local-clock value and resubmits the same transfer shape. On failure or abort, it completes `finished`. Remove calls `spi_target_abort()` and waits for the completion callback to exit.

## Dependencies
Depends on SPI target-capable controller support, asynchronous SPI messages, completions, and `local_clock()` from the scheduler clock API. It uses `do_div()` to split nanoseconds into seconds and microseconds and CPU-to-big-endian conversion for wire format.

## Integration points
The SPI driver name is `spi-slave-time`. It plugs into SPI target controllers as a protocol endpoint and can be exercised by any SPI master reading eight bytes. Target abort integration is identical to the system-control slave handler.

## Risks
The timestamp reflects submission time for the next response, not the exact edge time of the remote master's transaction. Seconds are truncated to 32 bits, which is sufficient for typical uptime but not indefinite operation. If the underlying controller reports an error or `spi_async()` fails, the loop terminates and requires reprobe to restart.

## Test/build signals
Build signals are SPI slave and scheduler-clock support. Runtime confidence comes from repeated eight-byte master reads showing monotonically increasing big-endian seconds/microseconds, clean termination during remove, and behavior across controller abort/error paths.
