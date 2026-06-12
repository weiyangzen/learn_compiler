# Research: sources/linux/arch/sparc/kernel/pci_fire.c

## Purpose
Implements support for the Sun4u FIRE PCIe host controller. The file owns FIRE-specific PBM initialization, MMIO/IOMMU programming, MSI queue management, and platform-driver registration for `pciex108e,80f0`.

## Important APIs/data structures
- `pci_fire_pbm_iommu_init()`: configures FIRE IOMMU register pointers, invalidates TLB state, allocates the IOMMU table, and enables translation/bypass modes.
- `struct pci_msiq_entry`: hardware MSI queue entry layout used by dequeue logic.
- `pci_fire_get_head()`, `pci_fire_dequeue_msi()`, `pci_fire_set_head()`: controller-specific queue operations consumed by the common MSI layer.
- `pci_fire_msi_setup()` / `pci_fire_msi_teardown()`: programs MSI-to-event-queue routing and valid bits.
- `pci_fire_msiq_alloc()` / `pci_fire_msiq_free()` / `pci_fire_msiq_build_irq()`: allocate queue memory, wire IMAP/ICLR interrupts, and enable queue processing.
- `pci_fire_hw_init()`: enables parity checking, fatal reset sources, core interrupts, TLU/LPU/DMC/PEC blocks.
- `pci_fire_pbm_init()` and `fire_probe()`: PBM construction and driver probe path.

## Control flow
- `fire_probe()` allocates `struct pci_pbm_info` and `struct iommu`, reads `portid`, then calls `pci_fire_pbm_init()`.
- `pci_fire_pbm_init()` sets `sun4u_pci_ops`, decodes registers from OF `reg`, populates resource windows via shared helpers, performs hardware init, initializes the IOMMU, enables MSI if configured, scans the PCI bus, and inserts the PBM into `pci_pbm_root`.
- When MSI is enabled, the common layer `sparc64_pbm_msi_init()` calls back into FIRE queue ops. IRQ handling later runs through the generic `sparc64_msiq_interrupt()` path in `pci_msi.c`, which uses these FIRE callbacks to fetch/dequeue/ack queue entries.

## Dependencies
- Shared PBM abstractions from `pci_impl.h`.
- IOMMU helpers: `iommu_table_init()`, `upa_readq()`, `upa_writeq()`.
- OF/platform APIs and NUMA definitions.
- Common MSI layer in `pci_msi.c`.
- Generic PCI scanning via `pci_scan_one_pbm()`.

## Integration points
- Exposes a `platform_driver` named `fire` matched on compatible string `pciex108e,80f0`.
- Reuses common `sun4u` config access from `pci_common.c`.
- Supplies a `sparc64_msiq_ops` vtable to the common MSI infrastructure.
- Publishes the initialized PBM in `pci_pbm_root` for later global traversal.

## Risks
- Error interrupts are explicitly left unimplemented (`XXX register error interrupt handlers XXX`), so controller faults may be under-reported.
- MSI queue IRQ routing uses a hard-coded single interrupt controller selection (`int_ctrlr = 1<<6`) with a comment noting missing iteration across controllers.
- IOMMU setup assumes a fixed virtual DMA window and a large TSB, with no OF override path.
- MSI queue allocation is a fixed 512 KiB order-based allocation; fragmentation could break MSI on long-lived systems.

## Test/build signals
- Build-time signal is successful linkage with MSI and IOMMU support.
- Probe-time printk banners (`SUN4U PCIE Bus Module`) and shared PCI resource logs indicate basic initialization.
- Runtime MSI bring-up is signaled by the common MSI layer’s queue/address printk lines once `sparc64_pbm_msi_init()` succeeds.
