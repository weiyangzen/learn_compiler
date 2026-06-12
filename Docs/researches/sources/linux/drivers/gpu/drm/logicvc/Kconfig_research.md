# Research: sources/linux/drivers/gpu/drm/logicvc/Kconfig

## Purpose
Defines the Kconfig entry for enabling the Xylon LogiCVC DRM display driver.

## Important APIs/Data Structures
The single symbol is `DRM_LOGICVC`, a tristate option depending on `DRM` and `OF || COMPILE_TEST`. It selects DRM client selection, KMS helper, KMS DMA helper, GEM DMA helper, REGMAP, and REGMAP MMIO.

## Control Flow
Kconfig evaluation exposes the driver only when DRM and OF or compile-test support are available. Selected helper symbols ensure the objects can use DMA GEM, mode-setting helpers, and MMIO regmap APIs.

## Dependencies
Depends on the kernel Kconfig system and DRM/regmap helper symbols. It does not include runtime code.

## Integration Points
Integrated by the parent DRM Makefile/Kconfig path and by `logicvc/Makefile`, which builds `logicvc-drm.o` when this symbol is enabled.

## Risks
Missing selects would surface as build failures in driver objects. Enabling under `COMPILE_TEST` can expose architecture-specific assumptions even without real hardware.

## Test/Build Signals
Build signal is `CONFIG_DRM_LOGICVC=m` or `y` producing `logicvc-drm.o`. Runtime probe still depends on compatible OF nodes and hardware resources.
