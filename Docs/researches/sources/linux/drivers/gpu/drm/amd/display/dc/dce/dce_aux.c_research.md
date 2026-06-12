# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_aux.c

## Purpose
Implements DCE DisplayPort AUX and I2C-over-AUX transfers. It arbitrates AUX register ownership, programs native AUX transactions into the AUX hardware FIFO, optionally routes transfers through DMUB, and wraps transfers in DP-compliant retry handling.

## Important APIs/data structures
- `dce110_aux_engine_construct()` initializes `struct aux_engine_dce110` and exposes timeout configuration when supported.
- `dce_aux_transfer_raw()` performs one direct hardware AUX transaction.
- `dce_aux_transfer_dmub_raw()` prepares DDC ownership then delegates to `dm_helper_dmub_aux_transfer_sync()`.
- `dce_aux_transfer_with_retries()` is the main caller-facing retry wrapper.
- Internal `struct aux_request_transaction_data` carries transaction type, action, address, length, delay, and data.

## Control flow
Direct transfers acquire the DDC pin in AUX mode, request software ownership of AUX registers, compose command/address bytes into `AUX_SW_DATA`, optionally append write payload, and assert `AUX_SW_GO`. Completion is polled through `AUX_SW_STATUS`; reply bytes are read only after an ACK status byte. The retry wrapper chooses direct or DMUB transfer based on debug flags and DDC availability, then handles ACK, ACKM write-status polling, AUX/I2C defer, invalid reply, timeout, NACK, HPD disconnect, and engine acquire failures with separate counters and delays.

## Dependencies
Depends on `dce_aux.h`, GPIO/DDC services, `core_types.h`, `dm_helpers.h`, `dm_event_log.h`, DMUB command headers, DCE register masks, and kernel delay helpers. It relies on the DC resource pool mapping DDC pin ids to AUX engines.

## Integration points
Link training, DPCD access, EDID-over-AUX, and other DP services call the exported raw or retry functions through DDC service code. DMUB integration allows legacy DDC AUX traffic to be forwarded to firmware while still using native DDC setup as a workaround.

## Risks
The retry state machine mutates payload fields during AUX ACKM write-status polling, so callers must not assume payload invariance on failure. Timeout programming and polling use hardware-specific units. AUX ownership can conflict with DMCU/DMUB. Reply-buffer size checks prevent overflow, but incorrect requested length or reply pointer handling can still cause failed transactions.

## Test/build signals
Build coverage is from DCE AUX object compilation. Runtime signals include reliable DPCD/EDID reads, correct handling of defer-heavy sinks, HPD-disconnect behavior, USB4 DPIA defer timing, and successful DMUB-routed transfers when enabled. No file-local unit tests exist.
