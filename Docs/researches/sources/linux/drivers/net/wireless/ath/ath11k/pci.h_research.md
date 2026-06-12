# Research: sources/linux/drivers/net/wireless/ath/ath11k/pci.h

## Purpose
This header defines ath11k PCI-private state and PCIe register constants used by reset, wake, LTSSM, link, QFPROM power, and MHI handoff paths. It also exposes the helper for mapping an MSI vector index to a Linux IRQ.

## Important APIs/Data Structures
`struct ath11k_pci` holds the `pci_dev`, back-pointer to `ath11k_base`, device ID, AMSS firmware path buffer, `mhi_controller`, MSI config pointer, previous MHI callback, PCI register-window cache, `window_lock`, ASPM flags, saved link control value, and DMA mask.

`enum ath11k_pci_flags` currently defines `ATH11K_PCI_ASPM_RESTORE`. The inline `ath11k_pci_priv` casts `ab->drv_priv` to the PCI-private object. `ath11k_pci_get_msi_irq` is the exported IRQ lookup function.

## Control Flow
The header has no standalone logic beyond the private-context accessor. Its constants are consumed by `pci.c` reset and power flows, while `struct ath11k_pci` is initialized during PCI probe and then passed into MHI, MSI, PM, and power-management helpers.

## Dependencies
It includes Linux MHI declarations and `core.h`, so it depends on ath11k core state, hardware parameters, device flags, and PCI/MHI type definitions.

## Integration Points
`pci.c` owns most uses of this header. `mhi.c` uses the PCI-private structure to attach and manage `mhi_controller`. `pcic.c` and other PCI-common users rely on `ath11k_pci_get_msi_irq` and the `ath11k_pci_priv` accessor when interacting with PCI-specific state.

## Risks
The register constants are hardware-specific and shared across reset sequences; incorrect values can leave the target in reset or break wake/link behavior. `register_window` is a host-side cache and must be updated only under `window_lock`. The `amss_path` fixed-size buffer must remain large enough for generated firmware paths.

## Test/Build Signals
Build coverage comes from `pci.c` and `mhi.c`. Runtime validation includes correct PCI private allocation, BAR window switching under load, ASPM disable/restore behavior, MHI firmware path construction, and IRQ lookup after MSI allocation.
