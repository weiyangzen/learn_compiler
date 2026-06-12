# Research: sources/linux/drivers/gpu/drm/atmel-hlcdc/Kconfig

## Purpose
This Kconfig file exposes the Atmel/Microchip HLCDC DRM driver as `DRM_ATMEL_HLCDC`, allowing the display-controller driver to be built in, built as a module, or disabled.

## Important APIs/Data Structures
The single symbol is `config DRM_ATMEL_HLCDC`, a tristate option labelled "DRM Support for ATMEL HLCDC Display Controller". It selects `DRM_CLIENT_SELECTION`, `DRM_GEM_DMA_HELPER`, `DRM_KMS_HELPER`, and `DRM_PANEL`.

## Control Flow
Kconfig resolution enforces dependencies on DRM, device tree, common clocks, and either the Atmel HLCDC MFD on ARM or `COMPILE_TEST`. If enabled, the Makefile builds `atmel-hlcdc-dc.o`.

## Dependencies
The driver requires `DRM`, `OF`, `COMMON_CLK`, and platform/MFD availability. The helper selections match the C code's use of DMA GEM objects, KMS atomic helpers, and panel/bridge integration.

## Integration Points
The option connects the MFD-provided HLCDC core to the DRM display driver. Device-tree compatible matching in `atmel_hlcdc_dc.c` determines the exact SoC description at runtime.

## Risks
The dependency permits compile testing without real hardware support, so runtime-only integration issues remain possible. Missing selected helper changes would surface as link failures.

## Test/Build Signals
Useful build signals are `CONFIG_DRM_ATMEL_HLCDC=m` and `=y` compile success, including `COMPILE_TEST`. Runtime signals include successful platform probe under an MFD parent and creation of DRM planes, CRTC, and outputs.
