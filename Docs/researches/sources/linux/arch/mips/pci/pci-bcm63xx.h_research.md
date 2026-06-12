# Research: sources/linux/arch/mips/pci/pci-bcm63xx.h

## Purpose
This header provides the BCM63xx PCI/PCIe platform interface shared between the host-bridge setup file and the BCM63xx PCI ops implementation. It centralizes SoC-specific includes, constants, and external symbol declarations needed for config-space access and controller registration.

## Important APIs/data structures
- `CARDBUS_PCI_IDSEL`: reserves an IDSEL value for the synthetic CardBus bridge.
- `PCIE_BUS_BRIDGE` and `PCIE_BUS_DEVICE`: encode the bridge/device bus numbers used during PCIe configuration.
- `extern struct pci_ops bcm63xx_pci_ops`, `bcm63xx_cb_ops`, `bcm63xx_pcie_ops`: platform config-space implementations provided elsewhere.
- `extern void __iomem *pci_iospace_start`: exported remapped I/O window base from `pci-bcm63xx.c`.

## Control flow
The header does not implement control flow itself. Its role is to let other BCM63xx PCI files agree on constants and cross-file symbols so initialization code can register controllers and the ops layer can use the shared I/O mapping base.

## Dependencies
- Pulls in Broadcom CPU, I/O, register, and PCI device headers.
- Depends on Linux PCI core types through including files that reference `struct pci_ops`.

## Integration points
- Included by `pci-bcm63xx.c` to access the ops declarations and bus constants.
- Intended for the BCM63xx PCI ops source to import the shared `pci_iospace_start` symbol and SoC register definitions.
- The fake CardBus IDSEL contract affects platform fixup behavior and device enumeration expectations.

## Risks
- The reserved `CARDBUS_PCI_IDSEL` value is a hard-coded platform assumption; a real device using that slot would conflict with the CardBus emulation model.
- The header exposes globals rather than wrapping access in helper functions, so ordering mistakes in initialization could surface as null or stale accesses.

## Test/build signals
- Build success indicates the BCM63xx PCI sources can resolve shared declarations without circular-definition issues.
- Runtime validation hinges on the corresponding implementation files honoring the declared bus numbering and exported `pci_iospace_start` mapping.
