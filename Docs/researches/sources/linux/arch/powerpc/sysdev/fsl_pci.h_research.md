# Research: sources/linux/arch/powerpc/sysdev/fsl_pci.h

## Purpose
Defines register layouts, constants, and exported interfaces for Freescale PCI/PCIe host bridge support.

## Important APIs/Data Structures
Contains hardware register offsets and bit definitions for revision IDs, link state, inbound/outbound window attributes, PME bits, and PCIe CSR fields. The main hardware model is `struct ccsr_pci`, with nested outbound/inbound window register structs. Declares `fsl_pcibios_fixup_bus()`, `fsl_pcibios_fixup_phb()`, `mpc83xx_add_bridge()`, `fsl_pci_immrbar_base()`, `fsl_pci_assign_primary()`, `fsl_pci_mcheck_exception()`, and the exported `fsl_pci_primary`.

## Control Flow
No executable logic. The constants and struct layouts are consumed heavily by `fsl_pci.c` and related code.

## Dependencies
Kernel-only header depending on PowerPC PCI controller types and `struct pt_regs`.

## Integration Points
Shared between the Freescale PCI implementation and any local code that needs direct register definitions or exported helper declarations.

## Risks
The register layout is hardware ABI. Any mismatch breaks MMIO programming throughout the PCI backend, especially ATMU and PME handling.

## Test/Build Signals
Build success requires the layout and declarations to match `fsl_pci.c`. Runtime validation is indirect through successful host-bridge setup and DMA/PME behavior.
