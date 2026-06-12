# Research: sources/linux/drivers/net/ethernet/synopsys/Makefile

## Purpose
This Makefile assembles the Synopsys DWC XLGMAC driver objects according to Kconfig selections.

## Important APIs/Data Structures
It defines `obj-$(CONFIG_DWC_XLGMAC) += dwc-xlgmac.o`, lists core objects in `dwc-xlgmac-objs`, and conditionally appends `dwc-xlgmac-pci.o` through `dwc-xlgmac-$(CONFIG_DWC_XLGMAC_PCI)`.

## Control Flow
At build time, enabling the core symbol links netdev, descriptor, hardware, common, and ethtool objects into `dwc-xlgmac.o`. Enabling PCI appends the PCI bus wrapper to the same module/built-in object.

## Dependencies
It depends on Kbuild variable conventions and the symbols defined in `Kconfig`.

## Integration Points
The file ties together `dwc-xlgmac-net.c`, `dwc-xlgmac-desc.c`, `dwc-xlgmac-hw.c`, `dwc-xlgmac-common.c`, `dwc-xlgmac-ethtool.c`, and optionally `dwc-xlgmac-pci.c`.

## Risks
Adding a bus glue object without the core symbol would not build because the append is nested under the core target. Any new source file providing referenced ops must be added here or unresolved symbols/build omissions will occur.

## Test/Build Signals
Build with `CONFIG_DWC_XLGMAC` alone and with `CONFIG_DWC_XLGMAC_PCI` enabled. Expected output is one XLGMAC object/module containing core objects and optional PCI registration.
