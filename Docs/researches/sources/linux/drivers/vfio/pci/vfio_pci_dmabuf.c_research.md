# Research: sources/linux/drivers/vfio/pci/vfio_pci_dmabuf.c

## Purpose

This file implements VFIO PCI dmabuf export for PCI BAR physical ranges. It lets userspace request a dmabuf file descriptor for page-aligned BAR ranges, supports peer-to-peer attachments, exposes a temporary iommufd mapping helper, and revokes mappings when the VFIO PCI device memory is disabled, reset, suspended, or closed.

## Important APIs and Data Structures

- `struct vfio_pci_dma_buf` stores the exported `dma_buf`, owning `vdev`, physical ranges, p2pdma provider, reference/completion state, and revoked flag.
- `vfio_pci_core_feature_dma_buf()` implements `VFIO_DEVICE_FEATURE_DMA_BUF`.
- `vfio_pci_dma_buf_iommufd_map()` exports a temporary helper for iommufd to recover a single MMIO physical range.
- `vfio_pci_core_fill_phys_vec()` validates userspace DMA range offsets against a physical start and length.
- `vfio_pci_core_get_dmabuf_phys()` maps a PCI BAR region index to p2pdma provider and physical vector.
- `vfio_pci_dma_buf_move()` revokes or unrevoke active dmabufs under `memory_lock`.
- `vfio_pci_dma_buf_cleanup()` drains and detaches dmabufs during VFIO close.

## Control Flow

Feature handling validates that the variant driver provides `get_dmabuf_phys`, checks the VFIO feature flags, copies the user request and range array, verifies page alignment and total size, ensures the BAR is mapped by VFIO, allocates the private object and physical vector, asks `pci_ops->get_dmabuf_phys()` for provider/ranges, takes a VFIO registration reference, exports the dmabuf, adds it to `vdev->dmabufs` under `memory_lock`, initializes revoked state from `__vfio_pci_memory_enabled()`, and returns an fd through `dma_buf_fd()`.

Dmabuf attach requires peer-to-peer and revocable attachments. Mapping rejects revoked buffers, converts `phys_vec` to an sg table, and increments the kref. Unmap frees the sg table and drops the kref. Release removes the object from the device list if it still belongs to the VFIO device, drops the VFIO registration reference, and frees memory.

Move/revoke walks active dmabufs, invalidates mappings under the dma-resv lock, waits for outstanding bookkeeping fences, drains the kref on revoke, and reinitializes the kref/completion so a later unrevoke can map again. Cleanup forces revoke, removes list ownership, nulls `vdev`, and drops registration references.

## Dependencies

The file depends on dma-buf, dma-resv, dma-buf mapping helpers, PCI p2pdma providers, VFIO device registration references, and the core `memory_lock`/memory-enabled helper from the VFIO PCI core.

## Integration Points

- `vfio_pci_core_ioctl_feature()` dispatches the dmabuf feature here.
- `vfio_pci_config.c` and `vfio_pci_core.c` call `vfio_pci_dma_buf_move()` around command-memory, power, and reset transitions.
- `vfio_pci_core_close_device()` calls `vfio_pci_dma_buf_cleanup()`.
- Variant PCI ops can override `get_dmabuf_phys`; the generic helper supports normal PCI BAR p2pdma ranges.
- iommufd imports `vfio_pci_dma_buf_iommufd_map()` through an exported module symbol.

## Risks

Revocation lifetime is the main risk. The kref/completion protocol must wait for active mappings before physical access becomes invalid. Cleanup and dmabuf release can race, so list ownership and `vdev` nulling must stay protected by `memory_lock`. Range validation must reject overflow, zero lengths, non-page-aligned ranges, and ranges beyond the BAR. The iommufd helper only supports one range and assumes move-notify means revoke, so extending this path requires a more complete interconnect contract.

## Test and Build Signals

Build with `CONFIG_VFIO_PCI_DMABUF`, dma-buf, p2pdma, and iommufd. Runtime signals include successful `VFIO_DEVICE_FEATURE_DMA_BUF` fd creation for a page-aligned BAR range, peer-to-peer attachment acceptance, rejection of non-peer attachments and invalid ranges, mapping failure while memory decode is disabled, remapping after decode is restored, and no leaks after device close while dmabufs remain open.
