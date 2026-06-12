# Research: sources/linux/drivers/pci/msi/api.c

## Purpose
This file implements exported PCI MSI/MSI-X APIs used by device drivers. It wraps internal MSI allocation, shutdown, affinity, dynamic MSI-X, vector lookup, and state-restore routines.

## Important APIs and Data Structures
Key exported APIs include `pci_enable_msi()`, `pci_disable_msi()`, `pci_msix_vec_count()`, `pci_enable_msix_range()`, `pci_msix_can_alloc_dyn()`, `pci_msix_alloc_irq_at()`, `pci_msix_free_irq()`, `pci_disable_msix()`, `pci_alloc_irq_vectors()`, `pci_alloc_irq_vectors_affinity()`, `pci_irq_vector()`, `pci_irq_get_affinity()`, `pci_free_irq_vectors()`, `pci_restore_msi_state()`, and `pci_msi_enabled()`. It uses `struct pci_dev`, `struct msix_entry`, `struct msi_map`, `struct irq_affinity`, and `struct msi_desc`.

## Control Flow
Legacy MSI/MSI-X functions call internal range enablers and cleanup helpers. The modern allocation path tries MSI-X first if allowed, then MSI, then INTx if allowed and only one vector is required. `pci_irq_vector()` resolves either legacy `dev->irq` or MSI domain virqs. Affinity lookup resolves the vector IRQ, obtains its MSI descriptor, and returns either a stored MSI affinity mask, `NULL`, or `cpu_possible_mask` for INTx. Freeing vectors disables MSI-X then MSI. Restore calls internal restore routines for MSI and MSI-X state.

## Dependencies
The file depends on internal `msi.h` helpers, MSI descriptor locking, IRQ affinity APIs, MSI domain support flags, PCI INTx control, and global `pci_msi_enable`.

## Integration Points
PCI drivers call these APIs when configuring interrupts. `pci_request_irq()` in `irq.c` consumes `pci_irq_vector()` results. SR-IOV and hotplug drivers also call MSI/MSI-X helpers for controller or VF interrupt handling.

## Risks
Legacy and modern APIs must not be mixed incorrectly; managed device enablement can double-free if `pci_free_irq_vectors()` is called after pcim-managed setup. Dynamic MSI-X allocation requires domain support and enabled MSI-X. INTx fallback only works for one vector and requires a valid `dev->irq`.

## Test and Build Signals
Tests should cover MSI-only, MSI-X, affinity allocation, INTx fallback, dynamic MSI-X allocation/free, vector lookup bounds, disable cleanup, `pci=nomsi` behavior through `pci_msi_enabled()`, and state restore after suspend or PCI error recovery.
