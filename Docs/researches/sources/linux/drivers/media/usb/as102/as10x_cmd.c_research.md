# Research: sources/linux/drivers/media/usb/as102/as10x_cmd.c

## Purpose
This file implements the core AS10x firmware command helpers for power, tuning, status, TPS, demod statistics, impulse response, and common command header/response parsing.

## Important APIs/data structures
The key shared buffers are `adap->cmd` and `adap->rsp`, both `struct as10x_cmd_t`. Public helpers include `as10x_cmd_turn_on()`, `as10x_cmd_turn_off()`, `as10x_cmd_set_tune()`, `as10x_cmd_get_tune_status()`, `as10x_cmd_get_tps()`, `as10x_cmd_get_demod_stats()`, `as10x_cmd_get_impulse_resp()`, `as10x_cmd_build()`, and `as10x_rsp_parse()`.

## Control flow
Each command increments `adap->cmd_xid`, builds a header with `as10x_cmd_build()`, fills the command-specific packed request body, transfers it through `adap->ops->xfer_cmd`, parses the expected response proc ID, then copies response fields back to caller-owned structures with endian conversion where needed.

## Dependencies
It depends on AS102 bus-adapter state, AS10x protocol definitions, and a functioning low-level `xfer_cmd` operation from the USB layer.

## Integration points
`as102_drv.c` calls these helpers from frontend operations and stream-control logic. The helpers are transport-neutral through `struct as102_priv_ops_t`.

## Risks
Callers must serialize access to `adap->cmd` and `adap->rsp`; this file does not lock internally. Protocol correctness depends on exact packed sizes and little-endian conversions. `as10x_cmd_get_tps()` writes the proc ID via the `get_tune_status` union member, which is layout-compatible but fragile and confusing.

## Test/build signals
Build validates all protocol structure references. Runtime validation includes successful tune, lock status, TPS, and statistics requests with expected response proc IDs and no `AS10X_CMD_ERROR` returns.
