# Research: sources/linux/drivers/media/usb/as102/as10x_cmd_stream.c

## Purpose
This file implements AS10x stream-control commands for hardware PID filters and firmware-controlled transport stream start/stop.

## Important APIs/data structures
Public helpers are `as10x_cmd_add_PID_filter()`, `as10x_cmd_del_PID_filter()`, `as10x_cmd_start_streaming()`, and `as10x_cmd_stop_streaming()`. They use the `add_pid_filter`, `del_pid_filter`, `start_streaming`, and `stop_streaming` union members of `struct as10x_cmd_t`.

## Control flow
Each helper builds a command header with a new transaction ID, fills the protocol-specific request body, sends through `adap->ops->xfer_cmd`, and validates the response proc ID with `as10x_rsp_parse()`. Add-filter also copies the returned firmware filter ID into the caller's `struct as10x_ts_filter`.

## Dependencies
The code depends on the AS10x command ABI, the AS102 bus adapter, and the USB transport xfer callback.

## Integration points
`as102_drv.c` calls add/delete filter from demux feed start/stop when `pid_filtering` is enabled. It calls start/stop streaming when `ts_auto_disable` requests explicit firmware stream gating.

## Risks
The stop command stores the transfer result in `int8_t error`, which can truncate some negative errno values returned by USB transport. PID filter index handling maps indices >=16 to `0xFF`, relying on firmware to allocate a filter slot.

## Test/build signals
Runtime validation includes feed start/stop with `pid_filtering=1`, checking returned filter IDs, and `ts_auto_disable=1`, checking firmware start/stop responses. Build validation catches command union or enum drift.
