# Research: sources/linux/drivers/gpu/drm/bridge/analogix/analogix-i2c-dptx.c

## Purpose
This file implements the reusable AUX-channel transaction helper for Analogix I2C-mapped DP transmitter pages. It converts DRM DP AUX messages into register writes/reads against the TX_P0 AUX control, address, status, and data-buffer registers.

## Important APIs/Data Structures
- `anx_dp_aux_transfer(struct regmap *map_dptx, struct drm_dp_aux_msg *msg)` is the exported helper.
- Internal helpers clear bits, poll for AUX completion, and write the 20-bit AUX address across three registers.
- `AUX_CH_BUFFER_SIZE` is 16 bytes, matching the hardware data buffer limit.
- `AUX_WAIT_TIMEOUT_MS` is 15 ms for waiting on `SP_AUX_EN` to clear.

## Control Flow
`anx_dp_aux_transfer()` validates the message length, encodes the request and length, writes outgoing data for write operations, writes the AUX address, writes command/control registers, starts the transaction by setting `SP_AUX_EN`, waits for completion, sets an ACK reply, reads incoming data for reads, clears the address-only bit, and returns the transferred byte count.

The wait path polls `SP_DP_AUX_CH_CTRL2_REG` until `SP_AUX_EN` clears, then reads `SP_AUX_CH_STATUS_REG`. Any nonzero status nibble is treated as a timeout-style failure.

## Dependencies
- Linux regmap and timing APIs.
- DRM DP helper request/reply constants and `struct drm_dp_aux_msg`.
- Register constants from `analogix-i2c-dptx.h`.

## Integration Points
- `analogix-anx78xx.c` uses this helper from its `drm_dp_aux.transfer` callback.
- Other I2C-mapped Analogix transmitter drivers can reuse the exported symbol if they provide a regmap for the DPTX page.
- DRM DP helpers consume the callback for EDID, DPCD, link training, and sink power transactions.

## Risks
- Only ACK and defer/error-free completion are modeled; detailed AUX status codes are collapsed into errors.
- Native and I2C reply type selection is simplified to I2C ACK in the helper.
- Zero-length address-only transactions are supported, but all nonzero messages must fit in the 16-byte hardware FIFO.
- Polling uses sleeps and timeouts, so broken hardware or powered-off pages surface as transfer timeouts.

## Test/Build Signals
- Build signal is the exported GPL symbol resolving for consumers.
- Runtime validation is successful DPCD and EDID access through a registered `drm_dp_aux`.
- Error logs identify AUX wait timeout, AUX status errors, and register-read failures.
