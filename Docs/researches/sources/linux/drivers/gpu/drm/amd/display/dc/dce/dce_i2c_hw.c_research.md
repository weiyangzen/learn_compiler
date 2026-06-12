# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.c

## Purpose
Implements the DCE hardware I2C engine used for DDC transactions. It arbitrates register ownership, configures timing/speed, packs up to four transactions into hardware registers and a circular buffer, waits for completion, reads replies, and releases hardware cleanly.

## Important APIs/data structures
- `acquire_i2c_hw_engine()` maps a DDC line to a `struct dce_i2c_hw`, opens the GPIO DDC line in hardware I2C mode, and configures the engine.
- `dce_i2c_submit_command_hw()` submits all payloads in an `i2c_command`.
- Constructors `dce_i2c_hw_construct()`, `dce100_i2c_hw_construct()`, `dce112_i2c_hw_construct()`, `dcn1_i2c_hw_construct()`, and `dcn2_i2c_hw_construct()` set generation-specific buffer size, speed, setup limit, and reset length.
- Internal helpers include `set_speed()`, `process_transaction()`, `execute_transaction()`, `get_channel_status()`, and `process_channel_reply()`.

## Control flow
Acquisition verifies hardware support and arbitration, opens DDC in hardware mode, deasserts reset, optionally wakes I2C memory, requests software register ownership, sets speed, selects the DDC engine, programs timing limits, and marks the shared hardware buffer in use. Each payload is translated to an I2C read/write with MOT when more payloads follow. When a transaction group is complete, the engine resets status, starts `DC_I2C_GO`, polls until not busy or timeout, and reads reply bytes for read payloads. Release resets status/engine when safe, disables the engine if allowed, restores HDCP speed, releases arbitration, applies a stuck-controller workaround, and optionally returns memory to low power.

## Dependencies
Depends on DDC GPIO services, resource pool state, DC debug/caps fields, generated I2C register metadata, and kernel delay helpers. It shares transaction action enums with the software backend via `dce_i2c_hw.h`.

## Integration points
The top-level `dce_i2c_submit_command()` uses this backend first. Resource initialization creates per-DDC hardware engines in `pool->hw_i2cs[]`. HDCP, EDID, and other DDC consumers observe this backend through generic I2C command submission.

## Risks
`process_transaction()` updates `buffer_used_bytes` after `length` has been decremented for writes, so buffer accounting is subtle and must be reviewed before changing batching logic. Arbitration with HW/DMCU/DMUB is fragile. Speed timing depends on firmware reference clock values and register availability. Release contains a workaround for a stuck SW ownership state, indicating hardware state can be inconsistent after boot without displays.

## Test/build signals
Build signals are successful compilation for DCE/DCN register variants. Runtime signals include stable EDID reads, no I2C bus lockups, correct fallback when acquisition fails, HDCP polling compatibility, low-power memory transitions, and absence of arbitration assertions.
