# Research: sources/linux/drivers/gpu/drm/bridge/analogix/Kconfig

## Purpose
This Kconfig file defines Analogix DRM bridge options for ANX6345, ANX78XX, the shared Analogix DP core, and ANX7625.

## Important APIs/Data Structures
Symbols include `DRM_ANALOGIX_ANX6345`, `DRM_ANALOGIX_ANX78XX`, hidden/shared `DRM_ANALOGIX_DP`, and `DRM_ANALOGIX_ANX7625`. They select DP/display helpers, KMS helper, regmap I2C, MIPI DSI, Type-C/role switch, and HDCP helpers as appropriate.

## Control Flow
Enabling a concrete Analogix bridge selects the common DP support where required. Dependency resolution ensures OF support for hardware described in device tree and additional subsystem availability for ANX7625 Type-C/USB role switching.

## Dependencies
ANX6345 depends on OF and selects `DRM_ANALOGIX_DP`, DP helpers, display helpers, KMS helper, and regmap I2C. ANX7625 depends on DRM, OF, TYPEC, and USB_ROLE_SWITCH.

## Integration Points
The Analogix Makefile maps these symbols to `analogix-anx6345.o`, `analogix-anx78xx.o`, `anx7625.o`, and `analogix_dp.o`.

## Risks
Feature selection must match each driver's includes and link dependencies. The shared `DRM_ANALOGIX_DP` symbol is tristate and hidden, so concrete drivers must select it correctly.

## Test/Build Signals
Build signals include each symbol as module and built-in, plus allmodconfig. Runtime signals are bridge probe, DP AUX support, and successful attach to upstream display pipelines.
