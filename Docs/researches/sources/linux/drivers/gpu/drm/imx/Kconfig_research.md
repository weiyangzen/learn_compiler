# Research: sources/linux/drivers/gpu/drm/imx/Kconfig

## Purpose
This Kconfig file pulls the i.MX DRM display driver submenus into the wider DRM configuration tree.

## Important APIs/Data Structures
- Sources `drivers/gpu/drm/imx/dc/Kconfig` for i.MX8 DC support.
- Sources `drivers/gpu/drm/imx/dcss/Kconfig` for i.MX8MQ DCSS support.
- Sources legacy IPUv3 and LCDC Kconfig files.

## Control Flow
Kconfig processing includes this file, which delegates option definitions to the subsystem-specific Kconfig files.

## Dependencies
- The referenced Kconfig files must exist and define their own dependency/select rules.
- The file is consumed by the kernel Kconfig build system.

## Integration Points
- Acts as the top-level entry point for i.MX DRM driver configuration.
- Enables Makefile symbols such as `CONFIG_DRM_IMX8_DC`, `CONFIG_DRM_IMX_DCSS`, `CONFIG_DRM_IMX`, and `CONFIG_DRM_IMX_LCDC` to be selected elsewhere.

## Risks
- Removing or renaming a sourced file breaks menu generation.
- Dependency correctness is delegated to child Kconfig files, so cross-driver conflicts are not handled here.

## Test/Build Signals
- `make menuconfig` or any Kconfig parse catches missing source paths.
- Build inclusion is visible through selected i.MX DRM config symbols.
