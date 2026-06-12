# Research: sources/linux/drivers/gpu/drm/nouveau/Kconfig

## Purpose

This Kconfig file exposes Nouveau driver configuration options and their dependency/select relationships. It controls whether the Nouveau DRM driver and related optional pieces are built.

## Important APIs/Data Structures

- `config DRM_NOUVEAU` is the primary tristate for open-source NVIDIA card support.
- `config NOUVEAU_PLATFORM_DRIVER` enables Tegra SoC GPU platform support when Nouveau and `ARCH_TEGRA` are present.
- `config NOUVEAU_DEBUG`, `NOUVEAU_DEBUG_DEFAULT`, `NOUVEAU_DEBUG_MMU`, and `NOUVEAU_DEBUG_PUSH` configure debug verbosity and extra checks.
- `config DRM_NOUVEAU_BACKLIGHT` controls backlight support.
- `config DRM_NOUVEAU_SVM` enables experimental shared virtual memory support.
- `config DRM_NOUVEAU_CH7006` and `config DRM_NOUVEAU_SIL164` control external encoder modules.

## Control Flow

Kconfig evaluation starts from `DRM_NOUVEAU`, which depends on DRM and PCI and selects required DRM, TTM, scheduler, I2C, firmware, power, and platform helper subsystems. Optional configs become visible only when their dependencies are satisfied. The selected symbols feed Kbuild conditionals in `Kbuild` and `dispnv04/i2c/Kbuild`.

## Dependencies

The main driver depends on `DRM && PCI`. It selects `IOMMU_API`, firmware loading/cache support, DRM helper libraries, TTM, GPUVM, scheduler, I2C bit-banging, power supply, and ACPI/video/backlight/input/thermal helpers on x86 ACPI systems. SVM additionally depends on `DEVICE_PRIVATE` and `STAGING`.

## Integration Points

This file integrates user-visible kernel configuration with build artifacts. The CH7006 option controls the `ch7006` I2C encoder module researched in this work item, while SIL164 controls a similar TMDS transmitter module included from the same nested Kbuild.

## Risks

Over-selecting dependencies can enlarge kernel builds or create unexpected subsystem requirements. Optional external encoder defaults are modular, so runtime support may depend on module availability even when Nouveau itself is built in. Debug options can change runtime overhead and log volume.

## Test/Build Signals

Signals include `olddefconfig`/`menuconfig` visibility, successful builds for `DRM_NOUVEAU=m` and `y`, and modular builds of `ch7006.ko` and `sil164.ko` when their symbols are enabled.
