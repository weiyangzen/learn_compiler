# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_fused_io.c

## Purpose
This file builds and executes three-command fused I/O transactions for HDCP-style atomic write, poll, and read sequences over I2C or AUX through DMUB firmware.

## Important APIs/Data Structures
- `dm_atomic_write_poll_read_i2c` and `dm_atomic_write_poll_read_aux` are the public entry points.
- `op_i2c_convert` and `op_aux_convert` translate `mod_hdcp_atomic_op_i2c` or `mod_hdcp_atomic_op_aux` operations into `union dmub_rb_cmd` fused request payloads.
- `atomic_write_poll_read` programs common DMUB command headers, poll timeout/mask, multi-command chaining, and aggregate timeout calculation.
- Commands use `struct dmub_cmd_fused_request`, request type values such as `FUSED_REQUEST_WRITE`, `FUSED_REQUEST_POLL`, and `FUSED_REQUEST_READ`, and status `FUSED_REQUEST_STATUS_SUCCESS`.

## Control Flow
The I2C/AUX entry point validates `link`, derives the DDC line from `link->ddc->ddc_pin->pin_data->en`, converts write/poll/read operations into a fixed three-command array, executes the fused sequence via `dm_helpers_execute_fused_io`, copies firmware-returned buffer data into the caller's read operation, and returns success based on the first command status.

## Dependencies
The file includes `dc_fused_io.h`, `dm_helpers.h`, and `gpio.h`. It depends on DMUB ring-buffer command definitions, HDCP atomic operation structs, `dc_link` DDC metadata, and DM helper execution support.

## Integration Points
This is the DC/HDCP integration point for fused firmware-side I/O, allowing write-poll-read sequences to be submitted atomically instead of interleaving separate host-side AUX/I2C transactions.

## Risks
The code assumes `link->ddc`, `ddc_pin`, and `pin_data` are valid after only checking `link`. It also copies read data from `commands[0].fused_io.request.buffer`, even though the read operation is encoded in `commands[2]`; any firmware contract change around where readback data is returned would break callers. Size checks only ensure each op fits in the DMUB buffer, not that caller output storage is valid.

## Test/Build Signals
Build signals cover DMUB fused command layout and HDCP operation struct compatibility. Runtime signals include successful HDCP authentication steps, DMUB fused I/O completion before timeout, correct AUX/I2C readback bytes, and failure behavior when the poll phase times out.
