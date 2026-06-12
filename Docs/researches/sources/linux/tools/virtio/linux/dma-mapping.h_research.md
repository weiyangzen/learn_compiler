# Research: sources/linux/tools/virtio/linux/dma-mapping.h

## Purpose
Implements trivial DMA mapping helpers that translate between pointers, pages, and pseudo physical addresses for userspace tests.

## Important APIs/data structures
Important declarations/macros include `#define _LINUX_DMA_MAPPING_H`, `#define dma_alloc_coherent(d, s, hp, f) ({ \`, `#define dma_free_coherent(d, s, p, h) kfree(p)`, `#define dma_map_page(d, p, o, s, dir) (page_to_phys(p) + (o))`, `#define dma_map_page_attrs(d, p, o, s, dir, a) (page_to_phys(p) + (o))`, `#define dma_map_single(d, p, s, dir) (virt_to_phys(p))`, `#define dma_map_single_attrs(d, p, s, dir, a) (virt_to_phys(p))`, `#define dma_mapping_error(...) (0)`, `#define dma_unmap_single(d, a, s, r) do { (void)(d); (void)(a); (void)(s); (void)(r); } while (0)`, `#define dma_unmap_page(d, a, s, r) do { (void)(d); (void)(a); (void)(s); (void)(r); } while (0)`.

Observed top-level signals: `#define _LINUX_DMA_MAPPING_H`, `#define dma_alloc_coherent(d, s, hp, f) ({ \`, `#define dma_free_coherent(d, s, p, h) kfree(p)`, `#define dma_map_page(d, p, o, s, dir) (page_to_phys(p) + (o))`, `#define dma_map_page_attrs(d, p, o, s, dir, a) (page_to_phys(p) + (o))`.

## Control flow
This file has no independent runtime loop; it is included by imported kernel virtio/vhost code or tests during compilation.

## Dependencies
Direct dependencies: none beyond the including translation unit.

## Integration points
It is part of the local shim layer that lets kernel virtio headers and driver code compile in userspace under tools/virtio.

## Risks
Stub semantics may be weaker than real kernel semantics, especially for ordering, allocation, DMA, and locking APIs. Keep userspace-only assumptions out of shared kernel code.

## Test/build signals
The relevant signal is successful compilation of `virtio_test`, `vringh_test`, `vhost_net_test`, and ringtest variants that include this shim.
