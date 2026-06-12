# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_irq.c

## Purpose
`ice_irq.c` manages MSI-X interrupt allocation for the ICE PF. It tracks statically allocated vectors, dynamically allocatable vectors, and a separate virtual interrupt range used by SR-IOV VFs.

## Important APIs/Data Structures
- `ice_init_interrupt_scheme()` determines MSI-X vector limits, allocates PCI MSI-X vectors, initializes the xarray tracker, and initializes the VF virtual IRQ bitmap.
- `ice_clear_interrupt_scheme()` frees PCI vectors and deinitializes both trackers.
- `ice_alloc_irq()` allocates an interrupt from the tracker and, if needed and supported, calls `pci_msix_alloc_irq_at()` for dynamic MSI-X allocation.
- `ice_free_irq()` releases a tracked interrupt and calls `pci_msix_free_irq()` for dynamic entries.
- `ice_virt_get_irqs()` and `ice_virt_free_irqs()` reserve/release contiguous virtual vector ranges for VFs.
- `struct ice_irq_tracker` uses an xarray keyed by vector index. `struct ice_virt_irq_tracker` uses a bitmap plus base offset.

## Control Flow
1. `ice_init_interrupt_scheme()` reads total MSI-X vectors from function capabilities, fills default min/max values if not already set, computes `rest` for VF use, and chooses either minimum vectors for dynamic allocation capable devices or maximum vectors otherwise.
2. `pci_alloc_irq_vectors()` allocates the initial static range.
3. `ice_init_irq_tracker()` records total/static counts and initializes the xarray.
4. `ice_init_virt_irq_tracker()` allocates a bitmap for the remaining vectors with base `pf->msix.max`.
5. `ice_alloc_irq()` reserves a tracker entry with `ice_get_irq_res()`. If the entry index is beyond the static allocation and dynamic MSI-X is supported, it allocates that vector dynamically; otherwise it maps to `pci_irq_vector()`.
6. `ice_free_irq()` looks up the tracker entry, frees dynamic PCI MSI-X resources if applicable, and erases the tracker entry.

## Dependencies
- PCI MSI-X APIs: `pci_alloc_irq_vectors()`, `pci_free_irq_vectors()`, `pci_msix_can_alloc_dyn()`, `pci_msix_alloc_irq_at()`, `pci_msix_free_irq()`, and `pci_irq_vector()`.
- Linux xarray and bitmap allocation helpers.
- ICE capability field `pf->hw.func_caps.common_cap.num_msix_vectors`.
- Feature checks for Flow Director and RDMA to compute default vector demand.
- Net core helper `netif_get_num_default_rss_queues()`.

## Integration Points
- Used by LAN queues, RDMA IDC (`ice_alloc_rdma_qvector()`/`ice_free_rdma_qvector()`), and SR-IOV VF vector assignment.
- Stores allocation state in `pf->irq_tracker`, `pf->virt_irq_tracker`, and `pf->msix`.
- The virtual IRQ base corresponds to PF-relative register indices used by VF configuration paths.

## Risks
- The xarray tracker and PCI MSI-X allocation must stay synchronized; failure paths call `ice_free_irq_res()` to avoid leaks.
- `ice_free_irq()` logs and returns if the index is not tracked, so double free or corrupted map data can leak PCI dynamic vectors.
- `ice_virt_get_irqs()` assumes the virtual bitmap has been initialized and that callers request sane contiguous counts.
- The default vector calculation changes with RDMA and Flow Director flags, affecting available VF vector space.
- Dynamic allocation support changes initialization behavior: dynamic-capable systems allocate only the minimum static vectors at probe.

## Test/Build Signals
- Build requires modern PCI MSI-X dynamic allocation APIs and xarray/bitmap support.
- Runtime validation should cover static-only systems, dynamic MSI-X systems, RDMA vector allocation/free, Flow Director-enabled vector sizing, and SR-IOV VF vector reservation/release.
- Failure signals include negative `msi_map.index`, `-ENOENT` from virtual allocation, and error logs for untracked free attempts.
