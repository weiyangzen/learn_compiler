# Research: sources/linux/drivers/gpu/drm/display/Makefile

## Purpose

This Makefile assembles the DRM display helper module and the standalone DP AUX bus object from Kconfig-selected helper implementations.

## Important APIs/Data Structures

The main build targets are `obj-$(CONFIG_DRM_DISPLAY_DP_AUX_BUS) += drm_dp_aux_bus.o` and `obj-$(CONFIG_DRM_DISPLAY_HELPER) += drm_display_helper.o`. The composite object `drm_display_helper-y` always includes `drm_display_helper_mod.o` and conditionally includes bridge, DP, DSC, HDCP, HDMI, DP AUX char device, and DP CEC helper objects.

## Control Flow

Kbuild builds `drm_dp_aux_bus.o` as its own object when the AUX bus symbol is enabled. When `CONFIG_DRM_DISPLAY_HELPER` is enabled, Kbuild links a composite `drm_display_helper.o` from the base module file plus all feature-selected helper objects.

## Dependencies

The object list depends on the display Kconfig symbols. Several objects also depend on helpers outside this file, such as CEC core, HDMI codec support, DP MST support, and DRM core helper APIs, as selected by Kconfig.

## Integration Points

This Makefile connects display helper Kconfig to implementation files including `drm_bridge_connector.c`, `drm_dp_aux_dev.c`, `drm_dp_cec.c`, and `drm_dp_dual_mode_helper.c`. The module init/exit in `drm_display_helper_mod.c` initializes the DP AUX char device code when it is part of the composite object.

## Risks

Conditional object lists must match symbol availability. For example, `drm_display_helper_mod.o` calls DP AUX dev init/exit helpers that must be stubbed or present through internal headers when the char device helper is disabled. Adding a helper to Kconfig without adding its object here creates unresolved public APIs.

## Test/Build Signals

Successful builds across minimal and feature-rich `DRM_DISPLAY_HELPER` configurations are the key signal. `nm` or link logs should show only selected helpers in `drm_display_helper.o`, while `CONFIG_DRM_DISPLAY_DP_AUX_BUS` should produce a separate DP AUX bus object.
