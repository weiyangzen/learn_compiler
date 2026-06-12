# Research: sources/linux/sound/firewire/fcp.c

## Purpose

Implements Function Control Protocol and AV/C helper transactions for FireWire audio devices, including signal-format commands, plug information, response matching, timeout handling, deferred responses, and bus-reset retry notification.

## Important APIs and Data Structures

Exports `avc_general_set_sig_fmt()`, `avc_general_get_sig_fmt()`, `avc_general_get_plug_info()`, `fcp_avc_transaction()`, and `fcp_bus_reset()`. Internal structures include `struct fcp_transaction`, a global transaction list, `enum fcp_state`, and a FireWire response address handler.

## Control Flow

`fcp_avc_transaction()` adds a pending transaction, writes the command to `CSR_FCP_COMMAND`, waits for a matching response in `CSR_FCP_RESPONSE`, handles interim/deferred AV/C responses by waiting again, retries after bus resets/timeouts, and removes the transaction. The response handler filters by CTS, card/generation/node ID, and selected response bytes.

## Dependencies

Depends on Linux FireWire core, `snd_fw_transaction()` from `lib.c`, `amdtp_rate_table` for rate/SFC translation, and FCP/AVC constants from FireWire headers.

## Integration Points

Provides shared AV/C services to FireWire audio drivers that need generic plug/rate control. Drivers call `fcp_bus_reset()` from their update path to wake and retry pending commands.

## Risks

Response matching is only as strong as the caller's byte mask. Deferred commands have a driver-imposed timeout interval even though AV/C does not define a completion limit. The global transaction list must be empty on module exit.

## Test and Build Signals

Signals include module address-handler registration, AV/C status/control commands returning expected response lengths, timeout diagnostics, bus-reset retry behavior, and successful users of exported symbols linking.
