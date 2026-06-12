# Research: sources/linux/include/rdma/ib_umem_odp.h

## Purpose
`ib_umem_odp.h` defines on-demand paging extensions for RDMA user memory. It tracks MMU intervals, HMM DMA mappings, and page-fault-driven DMA mapping for ODP memory regions.

## Important APIs/Data Structures
- `struct ib_umem_odp` embeds `ib_umem` and adds an `mmu_interval_notifier`, owning thread group ID, `hmm_dma_map`, mutex, provider private pointer, page count, implicit-ODP flag, and page shift.
- Inline helpers convert from `ib_umem`, return start/end virtual address ranges, and compute ODP page count.
- With `CONFIG_INFINIBAND_ON_DEMAND_PAGING`, APIs allocate explicit, implicit, and child ODP umems; release them; map DMA pages under lock; and unmap DMA pages.
- Without ODP support, `ib_umem_odp_get()` returns `-EINVAL` and release is a no-op.

## Control Flow
ODP-capable providers allocate an ODP umem for a virtual range or an implicit anchor. MMU interval notifications invalidate mappings as CPU page tables change. On RDMA page fault or prefetch, the provider maps pages through `ib_umem_odp_map_dma_and_lock()` and later unmaps ranges as needed.

## Dependencies
The header depends on `rdma/ib_umem.h`, `rdma/ib_verbs.h`, Linux HMM DMA support, MMU interval notifier types, mutexes, and PID tracking.

## Integration Points
ODP extends normal RDMA memory registration into fault-driven memory access. It integrates provider page-fault handlers, HMM DMA mapping, MMU invalidation, and uverbs MR semantics.

## Risks
Concurrency is central: `umem_mutex` protects page mapping state and notifier counters. Implicit ODP umems cannot be DMA mapped and only anchor per-mm state. Incorrect start/end/page-shift calculations can map wrong user pages. Config stubs differ from user-memory stubs and return `-EINVAL`, which callers must handle.

## Test/Build Signals
Build signals include ODP-enabled and disabled configurations. Runtime signals include page fault mapping, invalidation during CPU unmap, child implicit-region allocation, DMA unmap boundaries, and provider cleanup without stale MMU notifiers.
