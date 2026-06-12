# Research: sources/linux/drivers/media/pci/b2c2/Makefile

## Purpose
This Makefile builds the B2C2 FlexCop PCI transport object and adds the include path for common B2C2 FlexCop code.

## Important APIs/Data Structures
- When `CONFIG_DVB_B2C2_FLEXCOP_PCI` is nonempty, `b2c2-flexcop-pci-objs` includes `flexcop-dma.o`.
- `flexcop-pci.o` is always part of the aggregate object definition.
- `obj-$(CONFIG_DVB_B2C2_FLEXCOP_PCI) += b2c2-flexcop-pci.o` selects the final object.
- `ccflags-y` includes `drivers/media/common/b2c2/`.

## Control Flow
There is no runtime control flow. The file composes the driver object at build time.

## Dependencies
- Controlled by `CONFIG_DVB_B2C2_FLEXCOP_PCI`.
- Requires common FlexCop headers and common code selected elsewhere in the media build.

## Integration Points
- Bridges the PCI-specific `flexcop-pci.o` and DMA helper with common B2C2 FlexCop infrastructure.
- Reached from the top-level PCI media Makefile through unconditional subdirectory descent.

## Risks
- Conditional inclusion of `flexcop-dma.o` must match the final object selection; otherwise DMA helpers could be missing from built-in/module builds.
- Include-path coupling to common B2C2 headers can break if the common directory is moved.

## Test/Build Signals
- Build with `CONFIG_DVB_B2C2_FLEXCOP_PCI=y` and `=m` to verify object composition.
- Build with the symbol disabled should produce no B2C2 PCI object despite subdirectory descent.
