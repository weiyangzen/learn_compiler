# Research: sources/linux/drivers/gpu/drm/bridge/analogix/analogix-anx6345.c

## Purpose
`analogix-anx6345.c` implements the Analogix ANX6345 LVTTL RGB to eDP/DisplayPort DRM bridge, including power sequencing, DP AUX, EDID, link training, panel coordination, connector registration, and I2C probe/remove.

## Important APIs/Data Structures
`struct anx6345` stores DP AUX, DRM bridge/connector, optional panel, regulators, reset GPIO, two I2C clients/regmaps, chip ID, DPCD cache, EDID pointer, lock, and power state. Key functions include `anx6345_poweron()`, `anx6345_poweroff()`, `anx6345_start()`, `anx6345_dp_link_training()`, `anx6345_get_modes()`, bridge attach/enable/disable, and `anx6345_i2c_probe()`.

## Control Flow
Probe allocates bridge state, locates optional panel, acquires regulators/reset GPIO, maps DPTX and TXCOM I2C addresses, powers on, verifies chip ID, and registers the bridge. Attach registers DP AUX and an eDP connector. Enable prepares/enables the panel, starts the transmitter, performs link training, and enables DP output. Mode probing powers the device if needed, checks downstream sink count, reads EDID over AUX, updates connector state, and falls back to panel modes.

## Dependencies
It depends on Linux I2C, GPIO, regulators, regmap, delays, OF platform, and DRM DP, bridge, EDID, panel, atomic connector, and probe helpers. It uses Analogix I2C DPTX/TX common register definitions.

## Integration Points
The driver sits in a DRM bridge chain and can drive an attached panel. AUX transfer delegates to `anx_dp_aux_transfer()` from shared Analogix code.

## Risks
Power sequencing is strict across reset and two regulators. Link training supports only 1.62 and 2.7 Gbps sink rates. The attach path rejects `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, so modern connectorless bridge chains are unsupported.

## Test/Build Signals
Runtime signals include chip ID detection, DP AUX registration, EDID read, 6bpc mode exposure, successful link training, panel prepare/enable, and clean I2C dummy-client cleanup.
