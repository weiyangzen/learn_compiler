# Research: sources/linux/drivers/pci/p2pdma.c

## Purpose

This file implements PCI peer-to-peer DMA memory support. It lets PCI devices publish BAR-backed memory as P2PDMA memory, allocates and frees that memory, exposes optional userspace mappings, and determines whether clients can DMA directly to a provider.

## Important APIs/Data Structures

- `struct pci_p2pdma` stores the allocation pool, publication flag, cached map types, and per-BAR `p2pdma_provider` records.
- `struct pci_p2pdma_pagemap` wraps `dev_pagemap` metadata for P2PDMA pages.
- Provider setup APIs include `pcim_p2pdma_init()`, `pcim_p2pdma_provider()`, and `pci_p2pdma_add_resource()`.
- Allocation APIs include `pci_alloc_p2pmem()`, `pci_free_p2pmem()`, `pci_p2pmem_alloc_sgl()`, and `pci_p2pmem_free_sgl()`.
- Discovery and routing APIs include `pci_p2pdma_distance_many()`, `pci_p2pmem_find_many()`, `pci_p2pdma_map_type()`, and `__pci_p2pdma_update_state()`.
- Sysfs/config helpers include `pci_p2pmem_publish()`, `pci_p2pdma_enable_store()`, and `pci_p2pdma_enable_show()`.

## Control Flow

Initialization allocates `struct pci_p2pdma`, initializes an xarray map cache, and records bus offsets for memory BARs. Adding a resource validates the BAR range, initializes the pool and sysfs group, creates a `MEMORY_DEVICE_PCI_P2PDMA` dev_pagemap, remaps pages, installs cleanup for userspace mappings, and adds the bus-address-backed range to a genalloc pool.

Distance calculation walks upstream bridges from provider and client, finds their common point, checks ACS redirection on the path, and decides whether direct bus-address mapping, host-bridge mapping, or no support is allowed. Host-bridge paths require CPU support or whitelist acceptance. Published providers are searched globally, scored by distance, and randomly selected among equally close providers.

Allocation uses the gen_pool owner pointer to hold a live `percpu_ref` for the dev_pagemap. Userspace mmap allocates pool memory and inserts individual pages while preventing private or offset mappings.

## Dependencies

The file depends on PCI topology helpers, ACS capability access, genalloc pools, dev_pagemap/memremap, RCU, xarray, percpu refs, scatterlists, sysfs, DMA mapping types, and architecture-specific CPU support checks.

## Integration Points

NVMe, RDMA, storage, and other PCI drivers can publish and consume P2PDMA memory through exported APIs. DMA mapping code consumes `pci_p2pdma_map_type()` and map state updates. Userspace can observe and allocate published memory through the `p2pmem` sysfs group.

## Risks

P2PDMA correctness is topology-sensitive: ACS redirection, host bridge behavior, and CPU/root-complex support can make direct DMA unsafe. The RCU lifetime of `pdev->p2pdma`, gen_pool owner refs, and dev_pagemap refs must remain aligned or pages can outlive providers. Userspace mmap failure paths must reset page counts and drop refs without invoking the P2PDMA folio-free path incorrectly.

## Test/Build Signals

- Build signal: exported P2PDMA APIs resolve for PCI clients.
- Sysfs signal: devices with added resources expose `p2pmem/size`, `available`, `published`, and `allocate`.
- Runtime signal: compatible clients return nonnegative distances and unsupported paths return `PCI_P2PDMA_MAP_NOT_SUPPORTED` or `-1`.
- Allocation signal: allocated P2P memory converts to bus addresses and frees through the gen_pool without ref leaks.
