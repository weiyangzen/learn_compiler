# Research: sources/linux/drivers/infiniband/hw/ocrdma/ocrdma_hw.h

## Purpose
`ocrdma_hw.h` is the public hardware-control interface for the OCRDMA driver. It exposes the mailbox and hardware helper functions implemented in `ocrdma_hw.c` and provides inline helpers for endian conversion, copying firmware payloads, and deriving user doorbell addresses. Consumers include device registration/removal code, verbs code, address-handle code, and statistics code.

## Important APIs and Data Structures
- Inline endian helpers: `ocrdma_cpu_to_le32()`, `ocrdma_le32_to_cpu()`, `ocrdma_copy_cpu_to_le32()`, and `ocrdma_copy_le32_to_cpu()`. They are active on big-endian builds and compile to direct `memcpy()` or no-op style behavior on little-endian builds.
- Doorbell helper: `ocrdma_get_db_addr()` computes a per-PD unmapped doorbell address from `dev->nic_info.unmapped_db`, `pdid`, and `db_page_size`.
- Hardware lifecycle: `ocrdma_init_hw()` and `ocrdma_cleanup_hw()`.
- Queue and interrupt helpers: `ocrdma_ring_cq_db()` and `ocrdma_get_irq()`.
- Device/config query APIs: `ocrdma_mbx_get_link_speed()`, `ocrdma_query_config()`, `port_speed_string()`, and `ocrdma_init_service_level()`.
- Resource mailbox APIs: PD allocation/deallocation, lkey allocation/deallocation, MR registration, CQ creation/destruction, QP creation/query/modify/destroy, SRQ create/query/modify/destroy, AV allocation/free, QP state/flush-list helpers, RDMA stats mailbox refresh, PD pool allocation/free, and link-state update.

## Control Flow
- This header does not implement driver flow beyond inline helpers, but it defines the call surface used by other OCRDMA modules.
- Device add code calls `ocrdma_init_hw()` before allocating upper-level driver resources, then uses query and link-state helpers.
- Verbs operations call resource mailbox functions to map RDMA core requests into firmware-created PDs, CQs, QPs, SRQs, and memory keys.
- Completion and polling code can use `ocrdma_ring_cq_db()` and QP flush-list helpers to coordinate hardware CQ state with software completion processing.
- Statistics code calls `ocrdma_mbx_rdma_stats()` through this header to issue the firmware stats command.

## Dependencies
- Includes `ocrdma_sli.h`, making all firmware command, response, bit-mask, state, and queue definitions available to users of this header.
- Uses `struct ocrdma_dev`, `struct ocrdma_pd`, `struct ocrdma_qp`, `struct ocrdma_cq`, `struct ocrdma_srq`, `struct ocrdma_ah`, `struct ocrdma_hw_mr`, and other driver-private structures declared in other OCRDMA headers.
- Uses RDMA core types such as `enum ib_qp_state`, `struct ib_qp_init_attr`, `struct ib_qp_attr`, and `struct ib_srq_attr`.
- Requires kernel integer types and endian helpers through the surrounding kernel include environment.

## Integration Points
- `ocrdma_main.c` uses hardware lifecycle, link speed, service level, PD pool, and link state APIs.
- `ocrdma_stats.c` includes this header to call `ocrdma_mbx_rdma_stats()` and to interpret stats structures from `ocrdma_sli.h`.
- Verbs and AH implementation files use the exported mailbox operations to implement RDMA core callbacks registered by `ocrdma_main.c`.
- `ocrdma_sli.h` is intentionally hidden behind this API for most hardware command consumers, while still providing wire-format structures for modules that need them.

## Risks
- The inline endian helpers operate in 32-bit units and assume lengths are multiples of four for meaningful conversion.
- `ocrdma_get_db_addr()` trusts PD IDs and NIC doorbell geometry; invalid PD IDs can compute invalid user-visible doorbell offsets.
- The header declares `ocrdma_query_config()` but this listed source set does not show its implementation; build coverage must ensure it is supplied elsewhere or removed if unused.
- Because this header exports many hardware mutators, changes to prototypes can ripple through verbs, stats, and main device lifecycle code.

## Test and Build Signals
- Build should catch mismatches between these declarations and implementations in `ocrdma_hw.c` or other OCRDMA modules.
- Big-endian build coverage is important because endian conversion helpers compile different logic under `__BIG_ENDIAN`.
- Runtime signals include successful device initialization through `ocrdma_init_hw()`, RDMA resource lifecycle through mailbox APIs, and correct user doorbell mapping for contexts that mmap doorbells.
