# Research: sources/linux/drivers/gpu/drm/bridge/lontium-lt9211.c

## Purpose
This file implements the Lontium LT9211 bridge for the currently supported 1x MIPI DSI input to 1x or dual-link LVDS output use case. It handles DSI host attachment, LVDS panel/bridge lookup, chip reset and power, RX auto-detection, timing programming, PLL configuration, LVDS output format selection, and dual-link LVDS channel ordering.

## Important APIs/Data Structures
- `struct lt9211` tracks the DRM bridge, device, paged regmap, MIPI DSI device, downstream panel bridge, reset GPIO, `vccio` regulator, and LVDS dual-link flags.
- `lt9211_regmap_config` uses a paged 16-bit logical address space selected through register `0xff`, with explicit readable/writable ranges and `REGCACHE_MAPLE`.
- Register configuration is split into `lt9211_system_init()`, `lt9211_configure_rx()`, `lt9211_autodetect_rx()`, `lt9211_configure_timing()`, `lt9211_configure_plls()`, and `lt9211_configure_tx()`.
- `lt9211_funcs` implements attach, mode validation, atomic enable/disable, atomic state helpers, and input bus format negotiation.

## Control Flow
Probe allocates bridge state, asserts reset low, parses DT for `vccio`, dual-link LVDS port ordering on ports 2/3, and output panel/bridge on port 2. It initializes I2C regmap, registers the DRM bridge, and attaches a MIPI DSI device to the host referenced by input endpoint port 0.

On atomic enable, the driver enables `vccio`, deasserts reset, obtains the negotiated LVDS output bus format and DE polarity, finds the adjusted display mode through connector/CRTC atomic state, validates chip ID, initializes the system, configures MIPI RX, auto-detects received width/height/format, writes mode timing, configures PLLs, and programs LVDS TX for JEIDA/SPWG, 18/24 bpp, single/dual-link, and channel swap. Atomic disable resets the chip, disables `vccio`, and marks the regcache dirty.

## Dependencies
- Kernel subsystems: I2C/regmap, MIPI DSI, DRM bridge/atomic, DRM OF LVDS helpers, panel bridge, GPIO, and regulator.
- DT graph uses port 0 for MIPI DSI input, port 2 for output panel/bridge, and optional ports 2/3 together for LVDS dual-link ordering.
- Kconfig symbol is `CONFIG_DRM_LONTIUM_LT9211`; Makefile target is `lontium-lt9211.o`.

## Integration Points
- Upstream DSI host receives a registered `mipi_dsi_device` with RGB888 video flags.
- Downstream panel or bridge is attached via `drm_bridge_attach()`.
- LVDS bus format negotiation comes from bridge atomic state and feeds TX register fields.
- `drm_of_lvds_get_dual_link_pixel_order()` maps DT port topology to LVDS channel ordering.

## Risks
- Atomic enable returns early on hardware errors but cannot propagate them back to the already-running commit path.
- `lt9211_autodetect_rx()` requires the incoming DSI stream to be active and recognized before output is configured; timing races can break enable.
- PLL stability polling allows up to 10 seconds, which is significant in modeset paths.
- Unsupported LVDS bus formats fall back to SPWG24 with a warning, which can hide downstream bridge/panel description issues.
- Reset/regulator sequencing is strict; regcache is dirtied only on disable.

## Test/Build Signals
- Build with `CONFIG_DRM_LONTIUM_LT9211`, MIPI DSI, DRM panel bridge, regmap, GPIO, regulator, and OF graph helpers.
- Probe tests should cover missing reset GPIO, missing `vccio`, absent DSI host, invalid DSI lane properties, and absent panel/bridge.
- Runtime validation should exercise single-link and dual-link LVDS, both odd/even pixel orderings, JEIDA/SPWG formats, clock limits 25-176 MHz, and error logs for RX size mismatch or unstable PLLs.
