# Research: sources/linux/drivers/gpu/drm/bridge/microchip-lvds.c

## Purpose
This file implements the Microchip SAM9X75 LVDS serializer DRM bridge. It maps the LVDS controller MMIO registers, enables the peripheral clock and runtime PM, configures LVDS serializer registers for 24-bit JEIDA/unbalanced/high-DEN operation, and forwards the output to a downstream LVDS panel bridge.

## Important APIs/Data Structures
- `struct mchp_lvds` stores device, MMIO base, pixel clock, panel pointer, DRM bridge, and panel bridge.
- Register helpers `lvds_readl()` and `lvds_writel()` access LVDSC registers.
- `lvds_serialiser_on()` disables write protection, waits for configuration status clear, writes `LVDSC_CFGR`, and enables serializer output via `LVDSC_CR_SER_EN`.
- `mchp_lvds_bridge_funcs` implements attach, enable, and disable.

## Control Flow
Probe requires an OF node, allocates a managed bridge, maps MMIO resource 0, gets `pclk`, locates the panel at graph port 1 endpoint 0, obtains the downstream bridge with `devm_drm_of_get_bridge()`, sets bridge type to LVDS, enables runtime PM, and registers the bridge.

Attach forwards the encoder to the panel bridge. Enable prepares/enables `pclk`, takes a runtime PM reference, and calls `lvds_serialiser_on()`. Disable releases runtime PM and disables the pixel clock.

## Dependencies
- Kernel subsystems: platform device, MMIO resource mapping, clock framework, runtime PM, DRM bridge/panel helpers, OF graph.
- Compatible string is `microchip,sam9x75-lvds`.
- Kconfig symbol is `CONFIG_DRM_MICROCHIP_LVDS_SERIALIZER`, dependent on `DRM_ATMEL_HLCDC`; Makefile target is `microchip-lvds.o`.

## Integration Points
- Upstream display controller attaches this bridge before the LVDS panel bridge.
- Downstream panel discovery uses both `of_drm_find_panel()` for deferral checks and `devm_drm_of_get_bridge()` for the actual bridge.
- The bridge exposes `DRM_MODE_CONNECTOR_LVDS`.

## Risks
- Enable is a void bridge callback; failures after `clk_prepare_enable()` or `pm_runtime_get_sync()` are logged but cannot abort the atomic commit, and the clock may remain enabled if runtime PM fails.
- Serializer configuration is hardcoded to JEIDA 24-bit and may not match all panels.
- Timeout in `lvds_serialiser_on()` logs and returns without propagating an error.
- There is no explicit remove callback to remove the bridge; it relies on managed resources and driver lifetime.

## Test/Build Signals
- Build with `CONFIG_DRM_MICROCHIP_LVDS_SERIALIZER`, `CONFIG_DRM_ATMEL_HLCDC`, clock, runtime PM, OF graph, and DRM bridge support.
- Probe tests should cover missing panel endpoint, panel deferral, missing `pclk`, bad MMIO resource, and runtime PM enable failure.
- Runtime tests should validate register write-protection unlock, configuration-status timeout handling, clock enable/disable balance, and panel bridge attach.
