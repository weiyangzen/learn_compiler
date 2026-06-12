# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/Kconfig

## Purpose

This Kconfig file defines the `DRM_HISI_HIBMC` option for the Hisilicon Hibmc DRM driver. It controls whether support for the Hibmc SoC display chipset is built in, built as the `hibmc-drm` module, or disabled.

## Important APIs/Data Structures

- `config DRM_HISI_HIBMC` is a tristate symbol named "DRM Support for Hisilicon Hibmc".
- Dependencies are `DRM` and `PCI`.
- It selects DRM client setup, display helpers, DisplayPort helpers, KMS helpers, VRAM helpers, TTM, TTM helper support, I2C, and bit-banged I2C.
- The help text identifies the module name as `hibmc-drm` when built as `M`.

## Control Flow

Kconfig evaluates prerequisites and exposes the option when DRM and PCI are enabled. Selecting the option pulls in helper subsystems required by Hibmc display, VRAM/TTM memory management, I2C, and DisplayPort support.

## Dependencies

The driver depends on PCI because Hibmc hardware is exposed as a PCI device. It selects DRM display and DP helpers used by the Hibmc DP files, VRAM/TTM helpers for framebuffer memory, and I2C helpers for display probing.

## Integration Points

- `sources/linux/drivers/gpu/drm/hisilicon/Makefile` uses `CONFIG_DRM_HISI_HIBMC` to enter the `hibmc/` directory.
- `sources/linux/drivers/gpu/drm/hisilicon/hibmc/Makefile` uses the same symbol to build `hibmc-drm.o`.
- The DP AUX, link, hardware, and serdes files rely on selected `DRM_DISPLAY_DP_HELPER`.

## Risks

- Missing selected helpers would break build or runtime paths for DP AUX, I2C, or VRAM/TTM use.
- The option name is Hisilicon-specific but the help text is brief; hardware matching details must be learned from the driver implementation outside this file.
- Changes to memory-helper selections can affect userspace framebuffer and dumb-buffer behavior.

## Test/Build Signals

- Build signal: `CONFIG_DRM_HISI_HIBMC=m` produces `hibmc-drm.ko`; built-in selection links the Hibmc driver into the kernel.
- Configuration signal: the option appears only when DRM and PCI are enabled.
