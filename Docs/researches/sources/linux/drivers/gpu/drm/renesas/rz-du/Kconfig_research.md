# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/Kconfig

## Purpose
This Kconfig file declares build-time options for the Renesas RZ/G2L Display Unit DRM driver and its embedded MIPI DSI encoder support.

## Important APIs and Data Structures
It defines `DRM_RZG2L_DU`, `DRM_RZG2L_USE_MIPI_DSI`, and `DRM_RZG2L_MIPI_DSI`. The main driver is tristate and the MIPI DSI support is split between a user-visible bool gate and a derived tristate.

## Control Flow
Kconfig dependency flow requires DRM, OF, Renesas architecture or compile-test, and VSP1 for the DU driver. Enabling the main DU option selects DRM client selection, GEM DMA, KMS helper, display helper, bridge connector, and videomode helpers. MIPI DSI defaults to the DU setting and selects DRM MIPI DSI.

## Dependencies
The DU option depends on `VIDEO_RENESAS_VSP1`, making the compositor path mandatory for this driver. DSI depends on `DRM_BRIDGE`, OF, and the DU option or compile-test.

## Integration Points
The Makefile uses these symbols to build `rzg2l-du-drm.o` and `rzg2l_mipi_dsi.o`. Kernel configuration controls whether source stubs or full driver objects are compiled.

## Risks
The hard dependency on VSP1 means missing media/VSP configuration prevents DU build or probe. The DSI option defaults on with DU, so DSI build failures can surface on configurations that enable the main driver unless dependencies are satisfied.

## Test and Build Signals
Useful build matrix entries include `DRM_RZG2L_DU=m`, `DRM_RZG2L_DU=y`, DSI enabled, and compile-test builds outside Renesas architectures.
