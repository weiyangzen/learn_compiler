# Research: sources/linux/drivers/gpu/drm/pl111/Kconfig

## Purpose

This Kconfig fragment defines the `DRM_PL111` option for the ARM PL111 CLCD DRM driver. It controls whether PL111 support is disabled, built in, or built as the `pl111_drm` module.

## Important APIs/Data Structures

The central symbol is `config DRM_PL111`, a tristate named "DRM Support for PL111 CLCD Controller". It has dependency constraints and selected helper subsystems:

- Depends on `DRM`.
- Depends on `ARM || ARM64 || COMPILE_TEST`.
- Depends on `VEXPRESS_CONFIG || VEXPRESS_CONFIG=n`.
- Depends on `COMMON_CLK`.
- Selects `DRM_CLIENT_SELECTION`, `DRM_KMS_HELPER`, `DRM_GEM_DMA_HELPER`, `DRM_BRIDGE`, and `DRM_PANEL_BRIDGE`.

## Control Flow

There is no runtime control flow. During kernel configuration, enabling `DRM_PL111` causes the Makefile to build `pl111_drm.o` and ensures required DRM/common-clock support is selected or present.

## Dependencies

The dependencies reflect hardware/platform scope and build requirements: ARM-class platforms or compile testing, DRM core, common clock APIs, and optional VExpress configuration handling.

## Integration Points

This file integrates PL111 into the DRM Kconfig menu and drives `obj-$(CONFIG_DRM_PL111)` in the local Makefile. The selected DRM bridge/panel/GEM helpers correspond to APIs used by the PL111 driver sources.

## Risks

Overly broad `select` use can force helper code on configurations that otherwise would not choose it. Platform dependencies may exclude valid non-ARM compile-test scenarios or accidentally allow builds missing board-specific support. Any source-level dependency on new DRM helpers must be reflected here.

## Test/Build Signals

Useful signals include `allyesconfig`, `allmodconfig`, ARM/ARM64 builds with `DRM_PL111=y` and `m`, and `COMPILE_TEST` builds. The expected module name from help text is `pl111_drm`.
