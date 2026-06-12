# Research: sources/linux/drivers/gpu/drm/ast/Kconfig

## Purpose
This Kconfig entry exposes the ASPEED AST PCI server GPU DRM driver as `CONFIG_DRM_AST`.

## Important APIs/Data Structures
- `config DRM_AST` is a tristate option named "AST server chips".
- It depends on DRM and PCI.
- It selects DRM client, GEM shmem, KMS helper, I2C, and bit-banged I2C algorithm support.

## Control Flow
There is no runtime flow. The Kconfig symbol controls whether the AST driver is compiled and whether required helper subsystems are selected.

## Dependencies
The selections mirror the driver's use of PCI probing, shmem-backed GEM objects, KMS helpers, and DDC over bit-banged I2C.

## Integration Points
`CONFIG_DRM_AST` drives the AST Makefile's `ast.o` object inclusion.

## Risks
The help text labels the driver experimental and warns about modesetting expectations. Missing I2C selections would break VGA/DDC connector support.

## Test/Build Signals
Build with `CONFIG_DRM_AST=y` and `=m`, with PCI and DRM enabled, and verify the composite `ast` module links all selected objects.
