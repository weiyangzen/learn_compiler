# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_mipi_dsi.h

## Purpose
This header declares the R-Car MIPI DSI bridge hooks used by DU output code to enable and disable the DSI pixel-clock and PHY path around atomic modesets.

## Important APIs and Data Structures
The public API is `rcar_mipi_dsi_pclk_enable(struct drm_bridge *, struct drm_atomic_state *)` and `rcar_mipi_dsi_pclk_disable(struct drm_bridge *)`. It forward-declares `struct drm_atomic_state` and `struct drm_bridge`.

## Control Flow
Enabled builds dispatch into the DSI implementation. Disabled builds provide empty inline functions, allowing DU code to compile without DSI support.

## Dependencies
The header depends on `CONFIG_DRM_RCAR_MIPI_DSI` and DRM bridge/atomic state types. It contains no hardware constants.

## Integration Points
DU output code calls these functions when an R-Car MIPI DSI bridge participates in a pipeline and the hardware needs explicit clock/PHY setup separate from generic bridge enable.

## Risks
The disabled stubs hide missing DSI support at compile time; platform topology and Kconfig must ensure DSI pipelines are not expected when the driver is absent. The enable function needs a valid atomic state from which it can locate the connector, CRTC, and adjusted mode.

## Test and Build Signals
Compile with DSI enabled and disabled. Runtime evidence is DSI bridge pre-enable clock setup and clean shutdown through the exported hooks.
