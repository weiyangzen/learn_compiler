# Research: sources/linux/arch/x86/include/asm/msi.h

## Purpose
Defines the x86-specific MSI message layout and preparation interface used by the interrupt-remapping and PCI MSI infrastructure.

## Important APIs/Data Structures
- `pci_msi_prepare()` is the x86-specific MSI domain preparation hook.
- `arch_msi_msg_data_t`, `arch_msi_msg_addr_lo_t`, and `arch_msi_msg_addr_hi_t` describe the packed x86 MSI message format, including alternate DMAR encodings.
- `x86_msi_msg_get_destid()` extracts the destination APIC ID from a message.
- `X86_VECTOR_MSI_FLAGS_SUPPORTED` and `X86_VECTOR_MSI_FLAGS_REQUIRED` describe the feature contract for the x86 vector MSI domain.

## Control Flow
- The file is mostly declarative. Control flow happens in the PCI/MSI implementation that fills these packed bitfields and uses the capability flags when constructing irq domains.

## Dependencies
- Depends on x86 hardware IRQ and irqdomain definitions.
- Packed layout assumes the standard x86 MSI message encoding and the DMAR alternate format.

## Integration Points
- Shared by PCI MSI setup, interrupt remapping, and IOMMU code that needs to interpret or construct x86 MSI payloads.
- The message structs are the common binary contract between higher-level irq code and the actual APIC/IOMMU encoders.

## Risks
- These bitfields are wire-format sensitive. Layout mistakes would send interrupts to the wrong vector or destination.
- The DMAR alternate union members make it easy to use the wrong interpretation if the caller does not track which format is active.

## Test/Build Signals
- The fixed `X86_MSI_BASE_ADDRESS_LOW/HIGH` constants and domain flags are the main build/runtime signals.
- Validation comes from successful MSI/MSI-X delivery and interrupt-remapping behavior on x86 platforms.
