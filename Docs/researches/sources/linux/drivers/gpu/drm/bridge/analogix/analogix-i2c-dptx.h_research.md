# Research: sources/linux/drivers/gpu/drm/bridge/analogix/analogix-i2c-dptx.h

## Purpose
This header defines the TX_P0 register map for Analogix I2C-mapped DisplayPort transmitter functionality and declares the shared AUX transfer routine.

## Important APIs/Data Structures
- `anx_dp_aux_transfer()` is the only function prototype.
- Register macros cover HDCP status/control, DP system control, video/audio control, timers, InfoFrame send control, main-link bandwidth/lane count/training controls, polling/debug controls, AUX control/status, DPCD address registers, and the AUX data buffer.
- Bit masks define link-training errors, enhanced-frame mode, HDCP controls, downspread and M calculation controls, and AUX command/address/length fields.

## Control Flow
The header has no direct control flow. Its constants enable `analogix-i2c-dptx.c` to perform AUX transactions and `analogix-anx78xx.c` to initialize HDCP, configure link bandwidth/lane count, control DP output, start link training, and send InfoFrames.

## Dependencies
- Requires DRM DP AUX message declarations for the exported prototype.
- Assumes kernel bit macro availability through including files.

## Integration Points
- Included by `analogix-anx78xx.h`, which makes TX_P0 definitions available to the ANX78xx bridge driver.
- The AUX register fields are the contract between the regmap helper and hardware.
- Link-training and HDCP constants are consumed by the ANX78xx driver during transmitter initialization and DP output setup.

## Risks
- TX_P0 fields are page-specific; using them with the wrong I2C client/regmap would program unrelated hardware.
- Hardware FIFO and length fields are fixed, so callers must observe the 16-byte AUX limit enforced by the C helper.
- Macro-only definitions carry no type or page safety.

## Test/Build Signals
- Compile-time failures catch missing macros or prototype mismatches.
- Functional signals include successful AUX reads/writes, DPCD link setup, and hardware training interrupt completion in consumers.
