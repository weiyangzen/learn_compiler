# Research: sources/linux/drivers/gpu/drm/arm/Kconfig

## Purpose
This Kconfig menu exposes ARM DRM display drivers under the `ARM devices` menu. It selects build options for HDLCD, Mali Display Processor, and sources the Komeda display Kconfig.

## Important APIs/data structures
The key configuration symbols are `DRM_HDLCD`, `DRM_HDLCD_SHOW_UNDERRUN`, and `DRM_MALI_DISPLAY`. Each symbol defines dependencies and selected DRM helper libraries. The file also includes `drivers/gpu/drm/arm/display/Kconfig`, which provides `DRM_KOMEDA`.

## Control flow
Kconfig evaluation enters the menu when `DRM` is enabled. Driver symbols become visible only when their architecture, device tree, and clock dependencies are satisfiable. If `DRM_MALI_DISPLAY` or `DRM_KOMEDA` is selected elsewhere, their corresponding build rules become active through the Makefiles.

## Dependencies
The ARM display drivers depend on `DRM`, `OF`, `COMMON_CLK`, and either ARM/ARM64 or `COMPILE_TEST`. They select common DRM KMS, GEM DMA, client, bridge, and videomode helpers as needed.

## Integration points
The menu is the top-level integration point for ARM DRM drivers. It hands Komeda configuration to the nested display Kconfig and links Kconfig choices to `drivers/gpu/drm/arm/Makefile`.

## Risks
Incorrect dependencies can expose drivers on unsupported platforms or hide compile-test coverage. Missing `select` entries can cause link errors when the driver uses helper APIs.

## Test/build signals
Expected signals are successful `allyesconfig`, `allmodconfig`, and targeted builds with `CONFIG_DRM_HDLCD`, `CONFIG_DRM_MALI_DISPLAY`, or `CONFIG_DRM_KOMEDA` built in or as modules.
