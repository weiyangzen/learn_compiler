# Research: sources/linux/drivers/infiniband/hw/erdma/erdma_verbs.h

## Purpose

`erdma_verbs.h` declares the ERDMA provider data model and verbs entry points used by the implementation files. It defines hardware/provider limits, memory translation table constants, user-context structures, PD/MR/QP/CQ/AH representations, protocol-specific QP state and modify masks, helper casts from ib_core objects, and function prototypes for the ERDMA verbs surface.

## Important APIs and Data Structures

- Capability constants include maximum PDs, WRs, ORD/IRD, SGEs, inline data, fast-reg page-list length, contexts, and inline MTT entries.
- `struct erdma_ucontext` stores ib_core context state, extended doorbell offsets, mmap entries for SQ/RQ/CQ doorbell pages, and a mutex-protected list of pinned user doorbell-record pages.
- `struct erdma_mtt` describes either continuous DMA-backed MTT storage or scatter/hierarchical vmalloc-backed storage with DMA page addresses and a `low_level` pointer.
- `struct erdma_mem` wraps `ib_umem`, MTT, page sizing, page offset/count, VA, and length.
- `struct erdma_mr` stores the ib_core MR plus ERDMA memory type, access flags, and validity.
- `struct erdma_av` and `struct erdma_ah` model RoCEv2 address-vector state including GRH fields, UDP source port, destination MAC/GID, and network type.
- `struct erdma_qp` combines ib_core QP state with reference counting, safe-free completion, state lock, delayed reflush work, either kernel or user queue resources, CQs, and protocol-specific attributes.
- `struct erdma_cq` stores ib_core CQ state, CQN, depth, associated EQN, and either kernel DMA CQ storage or user mapped CQ storage.

## Control Flow

The header itself does not execute logic, but it shapes control flow in the implementation. Inline helpers identify protocol mode (`erdma_device_iwarp`, `erdma_device_rocev2`), map ib_core embedded objects to ERDMA containers (`to_ectx`, `to_epd`, `to_emr`, `to_eqp`, `to_ecq`, `to_eah`, `to_emmap`), validate supported GID network types, and look up QPs/CQs by xarray ID.

The QP state enums and modify masks define which fields are meaningful for iWARP versus RoCEv2 transitions. The function prototypes form the verbs contract consumed by the device ops registration and by neighboring send/receive, CQ, CM, and AH implementation files.

## Dependencies

The header includes `erdma.h` and therefore depends on ERDMA core device definitions, command constants, and RDMA kernel types. It uses ib_core objects such as `struct ib_qp`, `struct ib_cq`, `struct ib_mr`, `struct ib_ucontext`, `struct ib_gid_attr`, `struct rdma_ah_attr`, `struct uverbs_attr_bundle`, `struct rdma_hw_stats`, and related enums.

## Integration Points

`erdma_verbs.c` consumes most definitions in this header for resource creation, memory registration, mmap, and state transitions. Other ERDMA files likely use QP/CQ lookup helpers, post-send/post-recv prototypes, CQ polling prototypes, AH conversion, CM close/drop helpers, and QP reference helpers. The header is also the local bridge between ib_core embedded object allocation and provider-specific state through `container_of` casts.

## Risks

- Structure layout changes affect embedded ib_core object ownership and allocation assumptions across the provider.
- Access flag conversion intentionally maps only selected `IB_ACCESS_*` bits; unsupported bits are silently ignored by `to_erdma_access_flags`.
- The MTT union overlays continuous and scatter metadata. Callers must branch on `continuous` before accessing `buf_dma` versus `dma_addrs`/`npages`/`level`.
- `ERDMA_MAX_INLINE` is derived from `struct erdma_sge`, so SGE layout changes alter advertised inline capacity.
- Protocol enum sizes differ: `erdma_qps_to_ib_qps` in the implementation uses the RoCEv2 count dimension for both protocols, so enum growth requires coordinated table review.

## Test and Build Signals

- Build signal: all files including this header must see the necessary RDMA and ERDMA type definitions through `erdma.h`; missing declarations will surface quickly because this header exposes many prototypes.
- ABI-sensitive tests should cover user context allocation, QP/CQ creation responses, mmap entry conversion, and memory registration after any structure or constant change.
- Static analysis should check `container_of` callsites and union access paths for invalid object type or protocol assumptions.
