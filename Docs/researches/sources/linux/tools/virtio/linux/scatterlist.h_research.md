# Research: sources/linux/tools/virtio/linux/scatterlist.h

## Purpose
Implements a compact userspace version of Linux scatterlist operations used by virtio rings and vringh tests.

## Important APIs/data structures
Important declarations/macros include `#define SCATTERLIST_H`, `#define sg_is_chain(sg)		((sg)->page_link & 0x01)`, `#define sg_is_last(sg)		((sg)->page_link & 0x02)`, `#define sg_chain_ptr(sg)	\`, `#define for_each_sg(sglist, sg, nr, __i)	\`, `static inline void sg_assign_page(struct scatterlist *sg, struct page *page)`, `static inline void sg_mark_end(struct scatterlist *sg)`, `static inline void sg_unmark_end(struct scatterlist *sg)`, `static inline void sg_init_table(struct scatterlist *sgl, unsigned int nents)`, `static inline dma_addr_t sg_phys(struct scatterlist *sg)`.

Observed top-level signals: `#define SCATTERLIST_H`, `#define sg_is_chain(sg)		((sg)->page_link & 0x01)`, `#define sg_is_last(sg)		((sg)->page_link & 0x02)`, `#define sg_chain_ptr(sg)	\`, `#define for_each_sg(sglist, sg, nr, __i)	\`, `static inline void sg_assign_page(struct scatterlist *sg, struct page *page)`, `static inline void sg_mark_end(struct scatterlist *sg)`, `static inline void sg_unmark_end(struct scatterlist *sg)`, `static inline void sg_init_table(struct scatterlist *sgl, unsigned int nents)`, `static inline dma_addr_t sg_phys(struct scatterlist *sg)`.

## Control flow
This file has no independent runtime loop; it is included by imported kernel virtio/vhost code or tests during compilation.

## Dependencies
Direct dependencies: `#include <linux/kernel.h>`, `#include <linux/bug.h>`.

## Integration points
It is part of the local shim layer that lets kernel virtio headers and driver code compile in userspace under tools/virtio.

## Risks
Stub semantics may be weaker than real kernel semantics, especially for ordering, allocation, DMA, and locking APIs. Keep userspace-only assumptions out of shared kernel code.

## Test/build signals
The relevant signal is successful compilation of `virtio_test`, `vringh_test`, `vhost_net_test`, and ringtest variants that include this shim.
