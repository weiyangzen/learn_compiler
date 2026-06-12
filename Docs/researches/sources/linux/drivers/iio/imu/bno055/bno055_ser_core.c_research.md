# Research: sources/linux/drivers/iio/imu/bno055/bno055_ser_core.c

## Purpose
This file implements the UART/serdev transport for the Bosch BNO055 IMU up to regmap register read/write operations. It handles the fragile BNO055 serial command protocol, then delegates IIO behavior to the shared BNO055 core.

## Important APIs/Data Structures
- `struct bno055_ser_priv` tracks expected command response, expected data length, response buffer, command status, RX finite-state-machine state, stale interrupted commands, completion, mutex, and serdev pointer.
- `bno055_ser_send_chunk()` writes short chunks and emits `send_chunk` tracepoints.
- `bno055_ser_do_send_cmd()` sends read/write commands in two-byte chunks with delays.
- `bno055_ser_send_cmd()` handles completion waits, stale interrupted commands, timeouts, retries, and hardware failure status.
- `bno055_ser_write_reg()` and `bno055_ser_read_reg()` implement the regmap bus.
- `bno055_ser_receive_buf()` parses `0xEE` status and `0xBB` data packets.
- `BNO055_SER_XFER_BURST_BREAK_THRESHOLD` is 22 for the shared buffer scan logic.

## Control Flow
Probe allocates transport state, installs serdev callbacks, opens the serial device, sets 115200 baud, no parity, no flow control, initializes a custom regmap bus, and calls `bno055_probe()` with `sw_reset=false`. For each regmap read or write, the driver prepares expected response state, transmits the command in guarded chunks, waits for the RX callback to complete the command, retries noncritical failures up to five times, and returns regmap-style status.

The RX path is a small state machine. It validates the packet start byte, reads status or data length, copies data into the pending response buffer only when safe, classifies protocol errors as critical or noncritical, and completes the command.

## Dependencies
- Depends on serdev, regmap, completions, mutexes, jiffies/timeouts, device-tree matching, and BNO055 tracepoints from `bno055_ser_trace.h`.
- Calls the shared core declared in `bno055.h` and imports `IIO_BNO055`.

## Integration Points
- Provides a regmap transport to `bno055_probe()`.
- Uses local tracepoints for command chunks, retries, reads, writes, and received packets.
- Device-tree compatible is `"bosch,bno055"`.
- Disables software reset in the core because a serial reset command can reset the chip without producing the expected response.

## Risks
- Serial communication is timing-sensitive: chunks larger than two bytes or pauses longer than the device timeout can desynchronize the IMU.
- Interrupted commands can leave stale in-flight responses; the driver tracks `cmd_stale` to wait before issuing the next command.
- Critical RX parse errors return `-EIO`, while noncritical device failures retry and may eventually map to `-EINVAL`.
- The protocol assumes only one outstanding request at a time.

## Test/Build Signals
- Build with `CONFIG_BOSCH_BNO055_SERIAL`; with tracing enabled, verify tracepoint references link.
- Runtime signals include successful serdev open and serial parameter setup, regmap reads/writes completing through packet responses, retry tracepoints only on recoverable failures, and common BNO055 probe success.
