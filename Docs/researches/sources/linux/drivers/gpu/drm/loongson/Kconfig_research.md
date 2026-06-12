# Research: sources/linux/drivers/gpu/drm/loongson/Kconfig

## Purpose
Defines the Kconfig entry for the Loongson DRM graphics/display controller driver.

## Important APIs/Data Structures
The symbol is `DRM_LOONGSON`, a tristate depending on `DRM && PCI` and `LOONGARCH || MIPS || COMPILE_TEST`. It selects DRM client selection, KMS helper, TTM, TTM helper, I2C, and bit-banged I2C support.

## Control Flow
Kconfig exposes the driver when the target architecture or compile-test mode is suitable and ensures memory-manager and DDC dependencies are enabled.

## Dependencies
Depends on kernel Kconfig, DRM, PCI, architecture symbols, TTM, and I2C options.

## Integration Points
Integrated with the local Makefile, which builds the `loongson` module when this symbol is enabled.

## Risks
The help text mentions LS7A and LS2K variants, while the listed source set implements LS7A1000/LS7A2000 descriptors. Compile-test may catch API drift but cannot validate hardware-specific register behavior.

## Test/Build Signals
Build signal is `CONFIG_DRM_LOONGSON=m` or `y` producing the `loongson` driver module or built-in object. Runtime probe requires supported PCI IDs.
