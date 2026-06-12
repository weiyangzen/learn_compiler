# Research: sources/linux/drivers/vfio/cdx/Makefile

## Purpose
This Makefile builds the VFIO CDX driver object.

## Important APIs and Data Structures
It creates `vfio-cdx.o` from `main.o` and conditionally adds `intr.o` under `CONFIG_GENERIC_MSI_IRQ`.

## Control Flow
`obj-$(CONFIG_VFIO_CDX)` controls whether the module/built-in object is emitted. The `ifdef CONFIG_GENERIC_MSI_IRQ` block adds MSI interrupt support only for kernels with the generic MSI IRQ infrastructure.

## Dependencies
The primary build dependency is `CONFIG_VFIO_CDX`; interrupt support additionally depends on `CONFIG_GENERIC_MSI_IRQ`.

## Integration Points
This Makefile ties `main.c` to optional MSI eventfd handling in `intr.c`. Without `intr.o`, the declarations in `private.h` provide static stubs returning unsupported IRQ setup.

## Risks
Build behavior changes with generic MSI support: user-visible IRQ ioctls may exist in the main code path but fail through stubs. Any future split of CDX support must update `vfio-cdx-objs`.

## Test and Build Signals
Useful signals are clean builds with and without `CONFIG_GENERIC_MSI_IRQ`, and object inspection showing `intr.o` present only in MSI-capable configurations.
