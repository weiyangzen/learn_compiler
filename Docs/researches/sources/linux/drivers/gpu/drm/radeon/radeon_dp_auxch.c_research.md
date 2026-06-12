# Research: sources/linux/drivers/gpu/drm/radeon/radeon_dp_auxch.c

## Purpose
`radeon_dp_auxch.c` implements native DisplayPort AUX channel transfers for Radeon hardware. It programs AUX registers directly, sends DP AUX/I2C-over-AUX requests, polls for completion, decodes replies, and returns data to DRM DP AUX callers.

## Important APIs and Data Structures
- `radeon_dp_aux_transfer_native(struct drm_dp_aux *aux, struct drm_dp_aux_msg *msg)` is the file's exported transfer routine.
- `aux_offset[]` maps AUX instances to register offsets.
- `AUX_RX_ERROR_FLAGS`, `AUX_SW_REPLY_GET_BYTE_COUNT()`, and `BARE_ADDRESS_SIZE` encode hardware protocol constants.
- The function recovers `struct radeon_i2c_chan` from `struct drm_dp_aux` via `container_of()` and uses the channel record for AUX instance, HPD selection, pad registers, and locking.

## Control Flow
The transfer rejects messages larger than 16 bytes and unsupported request types, determines whether the operation is read or write, computes AUX payload size, and takes the channel mutex. It switches the pad to AUX mode, configures `AUX_CONTROL` with HPD and enable bits, writes request/address/size bytes to AUX data registers, appends payload bytes for writes, clears the done ACK, and starts the transaction. It polls `AUX_SW_STATUS` up to 1000 iterations with short sleeps, handles timeout and RX error flags, reads the reply byte and optional payload, acknowledges completion, sets write return length when applicable, unlocks, and stores `msg->reply` from the hardware ACK nibble.

## Dependencies
The code depends on DRM DisplayPort AUX message definitions from `drm/radeon_drm.h` transitively and Radeon register definitions from `nid.h` and `radeon.h`. It uses `RREG32/WREG32`, Linux mutexes, `usleep_range()`, `dev_err()`, and `drm_dbg_kms_ratelimited()`.

## Integration Points
The function is plugged into Radeon I2C/AUX channel objects used by DisplayPort connectors during EDID reads, DPCD access, link training, and I2C-over-AUX operations. It shares channel locking and pad control with the Radeon connector/DDC infrastructure initialized by display modeset code.

## Risks
The implementation is polling-based with a fixed retry count; hardware that never signals completion returns `-EIO` after a delay. The instance index is derived from `i2c_id & 0xf` and is used to index a six-entry offset table, so invalid channel records would risk out-of-bounds access. Incorrect byte-count calculation or ACK handling can corrupt DP transactions. The function writes pad mode and AUX control registers directly, so concurrent users must respect the channel mutex.

## Test and Build Signals
Build coverage should include configurations where native AUX support is compiled and DP connector code assigns this transfer function. Runtime signals include successful DPCD reads, EDID retrieval over DP/eDP, link training without repeated `auxch hw never signalled completion` errors, and ratelimited debug messages only for real link errors or disconnects.
