# Research: sources/linux/drivers/gpu/drm/verisilicon/Kconfig

## Purpose
Defines the kernel configuration entry for the Verisilicon DC-series DRM display controller driver.

## Important APIs/Data Structures
The primary symbol is `DRM_VERISILICON_DC`, a tristate option named "DRM Support for Verisilicon DC-series display controllers". It selects bridge connector, DRM client selection, display helper, GEM DMA helper, KMS helper, REGMAP MMIO, and videomode helper support.

## Control Flow
Kconfig dependency resolution enables this driver only when DRM and COMMON_CLK are present and either RISCV or COMPILE_TEST is selected. When built as a module, the help text states the module name is `verisilicon-dc`.

## Dependencies
Depends on common DRM infrastructure and common clocks. It narrows real hardware enablement to RISC-V while retaining compile-test coverage elsewhere.

## Integration Points
The symbol gates the Verisilicon Makefile object list through `obj-$(CONFIG_DRM_VERISILICON_DC)`. Selected helpers correspond directly to APIs used by `vs_drm.c`, `vs_bridge.c`, and GEM DMA framebuffer support.

## Risks
Missing selected helpers would surface as link failures in the driver. The architecture dependency may hide integration problems on non-RISC-V unless COMPILE_TEST is used.

## Test/Build Signals
Build signals are Kconfig visibility, `CONFIG_DRM_VERISILICON_DC=m/y`, and successful module linkage of `verisilicon-dc`.
