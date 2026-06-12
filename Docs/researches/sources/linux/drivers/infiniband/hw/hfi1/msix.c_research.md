# Research: sources/linux/drivers/infiniband/hw/hfi1/msix.c

## Purpose
`msix.c` allocates, requests, maps, synchronizes, and frees MSI-X interrupt vectors for HFI1. It covers the general device interrupt, SDMA engine interrupts, kernel receive context interrupts, and netdev receive context interrupts.

## Important APIs and Data Structures
- `msix_initialize()` calculates the required vector count, allocates PCI MSI-X vectors, initializes `dd->msix_info`, and allocates `hfi1_msix_entry` metadata.
- `msix_request_irq()` is the internal allocator that marks a free vector, calls `pci_request_irq()`, records IRQ metadata, and requests IRQ affinity.
- `msix_request_general_irq()`, `msix_request_sdma_irq()`, `msix_request_rcd_irq()`, and `msix_netdev_request_rcd_irq()` request specific interrupt classes.
- `msix_request_irqs()` requests all general, SDMA, and kernel receive-context IRQs.
- `msix_free_irq()` releases a single vector and its affinity metadata.
- `msix_clean_up_interrupts()` releases every requested IRQ, metadata allocation, and PCI vector allocation.
- `msix_netdev_synchronize_irq()` synchronizes all netdev receive context IRQs.

## Control Flow
- Initialization counts one general vector, one per SDMA engine, one per kernel receive queue, and one per netdev context; it rejects counts that exceed `CCE_NUM_MSIX_VECTORS`.
- IRQ requests find the first unused vector under `msix_lock`, request the PCI IRQ, populate `msix_entries[nr]`, and best-effort pin affinity.
- Receive-context requests set `rcd->ireg`, `rcd->imask`, `rcd->msix_intr`, and remap hardware receive interrupt sources to the vector.
- SDMA requests set `sde->msix_intr` and remap SDMA interrupt sources.
- General IRQ requests require vector zero; any other allocation is freed and treated as an error.
- Cleanup iterates all possible vectors through `msix_free_irq()` before freeing metadata and PCI IRQ vectors.

## Dependencies
- Includes `hfi.h`, `affinity.h`, `sdma.h`, and `netdev.h`.
- Uses PCI MSI-X APIs: `pci_alloc_irq_vectors()`, `pci_irq_vector()`, `pci_request_irq()`, `pci_free_irq()`, and `pci_free_irq_vectors()`.
- Depends on HFI1 interrupt remap helpers and interrupt handlers for general, receive-context, NAPI receive, and SDMA interrupts.
- Uses HFI1 IRQ affinity helpers.

## Integration Points
- Device initialization calls `msix_initialize()` before requesting interrupts.
- SDMA and receive context setup consume the vector indices stored on `sdma_engine` and `hfi1_ctxtdata`.
- `netdev_rx.c` requests netdev receive context IRQs through `msix_netdev_request_rcd_irq()` and synchronizes them during queue disable.
- Cleanup must run before interrupt sources are disabled or metadata is discarded.

## Risks
- `msix_request_irq()` sets a bit before validating IRQ type; invalid type returns without clearing the bit, so callers must avoid invalid enum values.
- Partial failure in `msix_request_irqs()` returns immediately; higher-level init must call cleanup to release vectors already requested.
- General interrupt vector must be zero; vector allocation ordering must remain compatible with that invariant.
- Netdev IRQ synchronization assumes netdev contexts and their `msix_intr` fields are valid.

## Test and Build Signals
- Build signals include PCI IRQ API compatibility and availability of all referenced interrupt handlers/remap helpers.
- Runtime signals include the logged vector count, successful IRQ affinity assignment or nonfatal affinity warnings, receive and SDMA interrupts firing on expected vectors, and clean unload without active IRQs.
- Fault injection should cover vector allocation failure, request failure, affinity failure, and cleanup after partial setup.
