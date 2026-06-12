# Research: sources/linux/drivers/gpu/drm/renesas/shmobile/Kconfig

## Purpose
This Kconfig file declares the legacy Renesas SH Mobile DRM driver option.

## Important APIs and Data Structures
It defines `DRM_SHMOBILE` as a tristate option. Enabling it selects backlight class support, DRM client selection, KMS and display helpers, bridge connector support, GEM DMA helpers, and videomode helpers.

## Control Flow
Kconfig dependency flow requires DRM, PM, and either Renesas/SH-Mobile architecture support or compile-test. If selected as a module, the help text states the module is `shmob-drm`.

## Dependencies
The option depends on power management because the driver uses runtime and system PM hooks. It also needs DRM helper infrastructure and GEM DMA support.

## Integration Points
The Makefile uses `CONFIG_DRM_SHMOBILE` to build the `shmob-drm.o` aggregate object. Source files include CRTC, driver, KMS, and plane support.

## Risks
Legacy platform-data support remains part of the driver, so configuration may target both OF and non-OF users. Missing PM support prevents selection.

## Test and Build Signals
Useful signals are successful `m` and `y` builds under Renesas/SH-Mobile and compile-test configurations, and availability of the `shmob-drm` module when built modular.
