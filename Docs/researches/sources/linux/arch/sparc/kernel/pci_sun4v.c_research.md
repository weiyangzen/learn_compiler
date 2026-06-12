# Research: sources/linux/arch/sparc/kernel/pci_sun4v.c

## Purpose
Implements the sun4v virtual PCI host-controller backend. The file owns hypervisor-backed DMA mapping, legacy IOMMU and optional ATU/IOTSB management, sun4v MSI queue handling, PBM probing, and hvapi negotiation for virtual PCI and ATU services.

## Important APIs/data structures
- Per-CPU DMA batching: `struct iommu_batch`, `iommu_batch_start()`, `iommu_batch_add()`, `iommu_batch_flush()`, `iommu_batch_end()`.
- DMA ops: `dma_4v_alloc_coherent()`, `dma_4v_free_coherent()`, `dma_4v_map_phys()`, `dma_4v_unmap_phys()`, `dma_4v_map_sg()`, `dma_4v_unmap_sg()`, `dma_4v_supported()`.
- Legacy/ATU setup: `probe_existing_entries()`, `pci_sun4v_atu_alloc_iotsb()`, `pci_sun4v_atu_init()`, `pci_sun4v_iommu_init()`.
- MSI backend: `pci_sun4v_get_head()`, `pci_sun4v_dequeue_msi()`, `pci_sun4v_set_head()`, `pci_sun4v_msi_setup()`, `pci_sun4v_msi_teardown()`, `pci_sun4v_msiq_alloc()`, `pci_sun4v_msiq_build_irq()`.
- Probe path: `pci_sun4v_pbm_init()`, `pci_sun4v_probe()`, `pci_sun4v_scan_bus()`.

## Control flow
- On the first successful probe, the driver negotiates a supported PCI hvapi version, optionally registers the ATU hvapi group, and installs `dma_ops = &sun4v_dma_ops`.
- `pci_sun4v_probe()` allocates per-CPU batching pages once, then allocates PBM/IOMMU state and optional `struct atu`.
- `pci_sun4v_pbm_init()` sets `sun4v_pci_ops`, parses PBM resources and bus ranges, initializes the software IOMMU map by probing existing hypervisor mappings, optionally enables MSI through the common MSI layer, scans the bus, and then tries ATU/IOTSB initialization as an optional enhancement.
- DMA paths allocate software IOMMU ranges, batch hypervisor map/demap calls, and choose between legacy TSB and ATU/IOTSB paths based on device DMA mask.
- MSI queue IRQ handling is delegated through `sparc64_pbm_msi_init()` and the common `pci_msi.c` interrupt loop, using hypervisor calls to manage queue heads and MSI state.

## Dependencies
- Hypervisor APIs from `pci_sun4v.h` and generic sun4v hvapi registration functions.
- Shared PBM helpers, Linux DMA-map APIs, IOMMU common helpers, MSI common layer, OF/platform APIs.

## Integration points
- Matches `SUNW,sun4v-pci` as a `platform_driver`.
- Exposes `sun4v_dma_ops` globally by assigning `dma_ops`.
- Uses common `sun4v_pci_ops` from `pci_common.c`.
- Supplies a `sparc64_msiq_ops` implementation to `pci_msi.c`.

## Risks
- Hypervisor call failures are common error boundaries; some paths degrade to legacy IOMMU, while others fail probe.
- The driver probes and imports pre-existing firmware IOMMU mappings, so behavior depends on hypervisor/firmware handoff state.
- ATU support is optional and partially best-effort; allocation or hvapi failures merely disable the feature.
- DMA mapping code is complex and heavily interrupt-state-sensitive because batching requires local IRQs disabled.

## Test/build signals
- Probe logs negotiated hvapi versions and PBM NUMA placement.
- Successful MSI initialization uses the shared MSI printk output.
- Runtime DMA correctness is inferred from working device DMA; no self-tests are present.
