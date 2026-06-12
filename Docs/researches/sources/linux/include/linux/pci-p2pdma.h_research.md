# Research: sources/linux/include/linux/pci-p2pdma.h

## Purpose
Declares PCI peer-to-peer DMA provider, memory allocation, topology-distance, sysfs control, and DMA mapping classification helpers.

## Important APIs/Data Structures
`struct p2pdma_provider` identifies provider ownership and bus offset. `enum pci_p2pdma_map_type` classifies non-P2P, unsupported, bus-address, and host-bridge P2P transfers. Public APIs initialize providers, add resources, find suitable P2P memory, allocate/free P2P memory and scatterlists, publish memory, parse/show enable state, and query map type. `struct pci_p2pdma_map_state` caches provider and map classification.

## Control Flow
With `CONFIG_PCI_P2PDMA`, providers are initialized and resources are added from PCI BAR memory. Clients find a provider based on topology distance, allocate memory, and during DMA mapping call `pci_p2pdma_state()` to classify pages. The inline state helper only updates state for P2PDMA pages; otherwise it returns `PCI_P2PDMA_MAP_NONE`. Disabled builds return unsupported/null defaults.

## Dependencies
Includes `linux/pci.h` and references block devices, scatterlists, pages, devices, DMA addresses, and `is_pci_p2pdma_page()`.

## Integration Points
Block, NVMe, RDMA, and DMA mapping paths can use this API to route transfers directly between PCI devices when topology permits.

## Risks
P2P DMA across unsupported host bridges can fail or corrupt data, so `PCI_P2PDMA_MAP_NOT_SUPPORTED` must be honored. Bus-address mapping requires adding the provider bus offset. Disabled stubs can silently disable P2P via sysfs parsing.

## Test/Build Signals
Build coverage should include `CONFIG_PCI_P2PDMA` enabled and disabled. Runtime signals include provider resource publication, topology-distance decisions, P2P allocation/free, scatterlist creation, sysfs enable parsing, and DMA map-type selection.
