# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/Makefile

## Purpose
This Makefile maps RZ/G2L DU Kconfig symbols to kernel objects.

## Important APIs and Data Structures
The aggregate object is `rzg2l-du-drm-y`, built from CRTC, driver, encoder, and KMS objects. `rzg2l_du_vsp.o` is conditionally included when `CONFIG_VIDEO_RENESAS_VSP1` is enabled. `rzg2l_mipi_dsi.o` is built from `CONFIG_DRM_RZG2L_MIPI_DSI`.

## Control Flow
There is no runtime control flow. Build control links the listed objects into `rzg2l-du-drm.o` and emits it when `CONFIG_DRM_RZG2L_DU` is enabled.

## Dependencies
It depends on Kconfig resolving the DU, VSP1, and DSI symbols. Source-level dependencies among the compiled objects are handled by the kernel build system.

## Integration Points
The aggregate DU module corresponds to the module name mentioned by Kconfig help, `rzg2l-du-drm`. DSI remains a separate object/module controlled by its own symbol.

## Risks
Because Kconfig requires VSP1 for the DU driver, the conditional `rzg2l_du_vsp.o` should normally be present. Any mismatch between Kconfig dependencies and Makefile object selection would produce unresolved symbols or missing runtime functionality.

## Test and Build Signals
Build signals are successful compilation of `rzg2l-du-drm.o` and, when DSI is enabled, `rzg2l_mipi_dsi.o`. Module packaging should expose the expected DU module name.
