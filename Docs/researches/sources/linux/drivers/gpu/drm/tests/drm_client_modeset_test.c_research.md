# Research: sources/linux/drivers/gpu/drm/tests/drm_client_modeset_test.c

## Purpose
This file provides KUnit tests for client modeset command-line mode selection. It builds a connector with generated modes and verifies that parsed command-line modes select the expected DRM display mode.

## Important APIs/Data Structures
- `struct drm_client_modeset_test_priv` stores the test DRM device, backing device, and connector.
- `drm_client_modeset_connector_get_modes()` populates connector modes with no-EDID modes up to 1920x1200 plus analog NTSC and PAL modes.
- `drm_client_modeset_test_init()` allocates the DRM device, initializes the connector, adds helper callbacks, and enables interlace/doublescan.
- `drm_test_pick_cmdline_res_1920_1080_60()` checks a resolution/refresh command line against a DMT mode.
- `drm_test_pick_cmdline_named()` parameterizes named analog modes such as NTSC, NTSC-J, PAL, and PAL-M.

## Control Flow
The suite init allocates the private structure, KUnit device, DRM device, and connector. Each test parses a command line into `connector->cmdline_mode`, probes connector modes under the mode-config mutex, calls `drm_connector_pick_cmdline_mode()`, creates the expected mode, and compares the selected and expected modes with `drm_mode_equal()`.

## Dependencies
The file depends on DRM connector, EDID/mode helpers, DRM driver allocation helpers, atomic connector state helpers, probe helpers, and KUnit. It is included directly by `drm_client_modeset.c`, so it intentionally avoids `MODULE_*` macros.

## Integration Points
These tests cover the path from `drm_mode_parse_command_line_for_connector()` to connector probing and client modeset mode picking. The file complements the lower-level command-line parser tests by verifying selection among actual connector modes.

## Risks
The mode list is synthetic, so it validates selection logic but not EDID parsing. Named analog mode expectations map PAL-M to NTSC timing and rely on helper behavior for analog mode construction. Because the file is included by production source rather than compiled as a standalone module, build integration differs from most KUnit test files.

## Test/Build Signals
Build signals include successful inclusion from `drm_client_modeset.c` with DRM KUnit helpers available. Runtime success means `1920x1080@60` picks the DMT mode and named analog command lines pick the matching NTSC/PAL helper modes.
