# Research: sources/linux/drivers/gpu/drm/fsl-dcu/Kconfig

## Purpose
`Kconfig` declares the `DRM_FSL_DCU` configuration option for the Freescale DCU DRM driver and describes its build dependencies and selected helper subsystems.

## Important APIs and Data Structures
- `config DRM_FSL_DCU` is a tristate option named "DRM Support for Freescale DCU".
- Dependencies are `DRM`, `OF`, `ARM`, and `COMMON_CLK`.
- Selected subsystems include backlight class support, DRM client selection, DMA GEM helpers, KMS helpers, panel support, MMIO regmap, videomode helpers, and conditional `MFD_SYSCON` for `SOC_LS1021A`.

## Control Flow
Kconfig has no runtime control flow. It controls whether the FSL DCU driver is omitted, built in, or built as the `fsl-dcu-drm` module.

## Dependencies
The option depends on ARM device-tree systems with common clock and DRM support. Its selects ensure that the CRTC, plane, RGB connector, panel, and MMIO register access code can build.

## Integration Points
This option feeds the directory `Makefile`, which builds `fsl-dcu-drm.o` when `CONFIG_DRM_FSL_DCU` is enabled. It also integrates the driver into the broader DRM/KMS configuration menu.

## Risks
Because the option selects several helper libraries, changing dependencies can produce build failures on unsupported architectures or missing OF/clock configurations. The help text has a grammatical typo but no functional effect.

## Test and Build Signals
Build test `CONFIG_DRM_FSL_DCU=y` and `m` on supported ARM configurations. Expected module name is `fsl-dcu-drm`.
