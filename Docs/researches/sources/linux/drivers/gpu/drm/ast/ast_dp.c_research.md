# Research: sources/linux/drivers/gpu/drm/ast/ast_dp.c

## Purpose
`ast_dp.c` implements support for the integrated ASPEED DisplayPort transmitter used by newer AST devices.

## Important APIs/Data Structures
- `ast_astdp_mode_index_table[]` maps DRM resolutions to ASTDP firmware mode indices.
- `struct ast_astdp_connector_state` extends connector state with the selected mode index.
- `ast_dp_launch()` waits for DP MCU firmware execution and initializes EDID-read status.
- Encoder and connector helper tables implement mode validation, mode programming, enable/disable, EDID reading, detection, and state management.

## Control Flow
Detection wakes the DP PHY if needed, checks HPD and link-success bits, updates physical status, and returns connected to keep the logical connector available. Mode check stores a firmware mode index. Mode set writes MISC and video-format registers. Enable wakes PHY, performs link training, waits for retrace, and enables video; disable turns video off and sleeps PHY. EDID reads walk firmware-backed indexed registers with bounded retries.

## Dependencies
It depends on DRM atomic connector/encoder helpers, EDID helpers, AST register helpers, mode tables from VBIOS support, delay APIs, and `ast->modeset_lock`.

## Integration Points
`ast_2600.c` can call `ast_dp_launch()` during POST, and `ast_mode_config_init()` selects ASTDP output initialization based on `ast->tx_chip`.

## Risks
Only a fixed resolution-to-index table is supported, with a FIXME about refresh/flags. EDID extension blocks are not supported in the ASTDP custom reader. Detection reports connector connected even when physical status is disconnected, relying on fallback modes.

## Test/Build Signals
Test ASTDP probe, MCU launch timeout handling, hotplug detection, EDID reads, fallback no-EDID modes, link training, mode validation, and enable/disable cycles.
