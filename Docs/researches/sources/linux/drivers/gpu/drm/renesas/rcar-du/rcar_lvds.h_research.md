# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_lvds.h

## Purpose
This header exposes the small LVDS bridge helper API used by R-Car DU output routing and clock control code.

## Important APIs and Data Structures
The declared functions are `rcar_lvds_pclk_enable()`, `rcar_lvds_pclk_disable()`, `rcar_lvds_dual_link()`, and `rcar_lvds_is_connected()`. The only concrete type referenced is `struct drm_bridge`.

## Control Flow
Enabled builds call the LVDS implementation. Disabled builds return `-ENOSYS` for pixel-clock enable, make disable a no-op, and report false for dual-link and connected state.

## Dependencies
The header depends on the DRM bridge abstraction and `CONFIG_DRM_RCAR_LVDS`. It is designed for callers that may compile even when LVDS support is absent.

## Integration Points
DU output code can ask whether an LVDS bridge is connected or dual-link and can ask D3/E3 LVDS hardware to provide a pixel clock.

## Risks
The false/`-ENOSYS` stubs must not be mistaken for a disconnected-but-supported bridge in code that needs to distinguish configuration absence from runtime topology. Pixel-clock helpers are valid only for hardware with the extended PLL quirk.

## Test and Build Signals
Build both `CONFIG_DRM_RCAR_LVDS` enabled and disabled. Runtime signals are successful LVDS bridge attachment and clock enable/disable calls from DU paths that use LVDS as a clock source.
