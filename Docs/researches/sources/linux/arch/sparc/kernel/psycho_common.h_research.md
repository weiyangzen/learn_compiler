# Research: sources/linux/arch/sparc/kernel/psycho_common.h

## Purpose
This header defines the shared interface for Psycho-family PCI host-bridge support. It documents config-space address encoding, exposes the inline address-construction helper, names the shared error categories, and declares the common initialization and error-entry functions implemented in `psycho_common.c`.

## Important APIs/Data Structures
- Macros: `PSYCHO_CONFIG_BASE()`, `PSYCHO_CONFIG_ENCODE()`.
- Inline helper: `psycho_pci_config_mkaddr()`.
- Error enum: `enum psycho_error_type { UE_ERR, CE_ERR, PCI_ERR }`.
- Function declarations: `psycho_check_iommu_error()`, `psycho_pcierr_intr()`, `psycho_iommu_init()`, `psycho_pbm_init_common()`.

## Control Flow
There is no runtime flow beyond the inline helper. `psycho_pci_config_mkaddr()` combines PBM config-space base bits with bus/device/function/register encoding to produce the address used by low-level PCI config accessor helpers.

## Dependencies
- Depends on definitions of `struct pci_pbm_info`, `struct platform_device`, and `irqreturn_t` supplied by includers.
- Used by `psycho_common.c` and by host-bridge code that needs shared bring-up or error handling.

## Integration Points
The header is the contract between common Psycho logic and chip-specific host-bridge drivers. In particular, `psycho_pci_config_mkaddr()` is consumed by runtime error handling that needs to inspect PCI status, and the declarations expose the canonical IOMMU/PBM bring-up routines.

## Risks
Because the config-address encoding is hard-coded from the U2P manual, any misuse on nonconforming hardware would misaddress PCI config space silently. The header also relies on includers to provide the right type context rather than including every dependency directly, which keeps it light but increases coupling.

## Test/Build Signals
Primary build signals are successful inlining and linkage of consumers in `psycho_common.c` and related bridge drivers. Runtime validation comes indirectly from correct PCI config-space accesses and from common error handling being callable from multiple controller implementations.
