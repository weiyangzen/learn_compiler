# Research: sources/linux/drivers/pci/endpoint/functions/Makefile

## Purpose
This Makefile maps PCI endpoint function Kconfig symbols to their driver objects.

## Important APIs/data structures
- `obj-$(CONFIG_PCI_EPF_TEST) += pci-epf-test.o`
- `obj-$(CONFIG_PCI_EPF_NTB) += pci-epf-ntb.o`
- `obj-$(CONFIG_PCI_EPF_VNTB) += pci-epf-vntb.o`
- `obj-$(CONFIG_PCI_EPF_MHI) += pci-epf-mhi.o`

## Control flow
There is no runtime control flow. This file is a build-time object selection layer.

## Dependencies
- Controlled by symbols from `drivers/pci/endpoint/functions/Kconfig`.
- Built only when the parent endpoint Makefile descends into `functions/`, which requires `CONFIG_PCI_ENDPOINT`.

## Integration points
- Adds endpoint function drivers to the endpoint subsystem build.
- Supports both built-in and modular builds through standard `obj-$(CONFIG_...)` semantics.

## Risks
- Missing object entries would make Kconfig symbols ineffective.
- Symbol/object mismatches can cause link omissions or module naming surprises.

## Test/build signals
- Enabling each `CONFIG_PCI_EPF_*` symbol should produce the corresponding object or module.
- Endpoint allmodconfig-style builds should compile all four function drivers when dependencies are met.
