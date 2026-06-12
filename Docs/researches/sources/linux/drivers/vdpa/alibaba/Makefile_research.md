# Research: sources/linux/drivers/vdpa/alibaba/Makefile

## Purpose
This Makefile builds the Alibaba ENI vDPA driver object when `CONFIG_ALIBABA_ENI_VDPA` is enabled.

## Important APIs/data structures
The only build rule is `obj-$(CONFIG_ALIBABA_ENI_VDPA) += eni_vdpa.o`, using standard kbuild object selection.

## Control flow
When the Kconfig symbol is disabled, no Alibaba ENI object is built. When it is built-in or module-enabled, kbuild compiles `eni_vdpa.c` into either the kernel image or a module according to the symbol value.

## Dependencies
The Makefile depends on the `ALIBABA_ENI_VDPA` Kconfig symbol, which in turn depends on PCI MSI and x86 and selects the legacy virtio PCI library.

## Integration points
This file is reached from the top-level `drivers/vdpa/Makefile` through the `alibaba/` subdirectory entry. It connects the Kconfig choice to `eni_vdpa.c`.

## Risks
The file is minimal; the main risk is symbol drift between Kconfig and Makefile names, which would omit the driver from builds.

## Test/build signals
Enabling `CONFIG_ALIBABA_ENI_VDPA=m` should produce the `eni_vdpa` module. Build logs should show `drivers/vdpa/alibaba/eni_vdpa.o` being compiled.
