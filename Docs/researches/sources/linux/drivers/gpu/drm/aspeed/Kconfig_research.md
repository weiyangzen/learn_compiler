# Research: sources/linux/drivers/gpu/drm/aspeed/Kconfig

## Purpose
This Kconfig entry exposes the ASPEED BMC GFX DRM driver as `CONFIG_DRM_ASPEED_GFX`.

## Important APIs/Data Structures
- `config DRM_ASPEED_GFX` is a tristate option named "ASPEED BMC Display Controller".
- Dependencies require DRM, device tree, MMU, and either `ARCH_ASPEED` or compile-test coverage.
- Selected helpers include KMS, GEM DMA, client selection, optional CMA/DMA_CMA, and `MFD_SYSCON`.

## Control Flow
There is no runtime flow. Kconfig controls whether the driver can be built into the kernel or as the `aspeed_gfx` module.

## Dependencies
The option models the driver's use of platform/OF discovery, syscon regmap access, DMA-backed GEM buffers, and KMS helper infrastructure.

## Integration Points
The symbol drives the Makefile object selection for the ASPEED GFX driver.

## Risks
Missing `MFD_SYSCON`, CMA, or DMA helper selections would break probe or framebuffer allocation. The help text mentions AST2500, while the code also matches AST2400 and AST2600.

## Test/Build Signals
Build with `CONFIG_DRM_ASPEED_GFX=y` and `=m`, including `COMPILE_TEST`, and confirm module naming as `aspeed_gfx`.
