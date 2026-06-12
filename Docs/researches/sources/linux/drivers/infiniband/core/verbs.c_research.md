# Research: sources/linux/drivers/infiniband/core/verbs.c

## Purpose

This file implements a large part of the RDMA/InfiniBand kernel verbs core: common exported helpers for event/status text, link speed conversion, protection domains, address handles, shared receive queues, queue pairs, completion queues, memory regions, multicast attach/detach, XRC domains, work queues, VF management pass-throughs, scatterlist-to-MR page mapping, QP drain helpers, RDMA netdev allocation/initialization, and hardware stats object allocation. It acts as a policy and lifetime-management layer between upper RDMA consumers/uverbs and provider drivers exposed through `struct ib_device_ops`.

## Important APIs/Data Structures

- Exported text/rate helpers include `ib_event_msg()`, `ib_wc_status_msg()`, `ib_rate_to_mult()`, `mult_to_ib_rate()`, `ib_rate_to_mbps()`, and `ib_port_attr_to_speed_info()`.
- Link/transport helpers include `rdma_node_get_transport()`, `rdma_port_get_link_layer()`, and `ib_get_eth_speed()`.
- PD APIs include `__ib_alloc_pd()` and `ib_dealloc_pd_user()`, with `struct ib_pd`, restrack entries, `local_dma_lkey`, optional internal DMA MR, and unsafe global rkey support.
- AH APIs include `rdma_copy_ah_attr()`, `rdma_replace_ah_attr()`, `rdma_move_ah_attr()`, `rdma_create_ah()`, `rdma_create_user_ah()`, `rdma_modify_ah()`, `rdma_query_ah()`, and `rdma_destroy_ah_user()`. These manage `struct rdma_ah_attr`, `struct ib_ah`, GRH fields, RoCE DMAC resolution, and `struct ib_gid_attr` references.
- Packet/GID helpers include `ib_get_rdma_header_version()`, `ib_get_gids_from_rdma_hdr()`, and `ib_init_ah_attr_from_wc()`.
- SRQ APIs include `ib_create_srq_user()`, `ib_modify_srq()`, `ib_query_srq()`, and `ib_destroy_srq_user()`.
- QP APIs include `ib_create_qp_user()`, `ib_create_qp_kernel()`, `ib_open_qp()`, `ib_close_qp()`, `ib_modify_qp_with_udata()`, `ib_modify_qp()`, `ib_query_qp()`, `ib_destroy_qp_user()`, `ib_qp_usecnt_inc()`, `ib_qp_usecnt_dec()`, and `ib_modify_qp_is_ok()`.
- `qp_state_table` encodes legal QP state transitions and required/optional attribute masks by QP type.
- CQ APIs include `__ib_create_cq()`, `rdma_set_cq_moderation()`, and `ib_destroy_cq_user()`.
- MR APIs include `ib_reg_user_mr()`, `ib_advise_mr()`, `ib_dereg_mr_user()`, `ib_alloc_mr()`, `ib_alloc_mr_integrity()`, `ib_map_mr_sg_pi()`, `ib_map_mr_sg()`, and `ib_sg_to_pages()`.
- Other exported surfaces cover multicast, XRC domains, WQs, VF controls, drain helpers, RDMA netdev allocation/init, and `rdma_hw_stats` allocation/free.

## Control Flow

Object creation wrappers allocate core or driver-sized objects, initialize core fields and restrack metadata, call the provider operation, then increment dependent object use counts or publish restrack state only after provider success. Destruction wrappers generally reject nonzero `usecnt`, call the provider destroy/dealloc operation, then drop references, restrack state, and memory.

Address-handle setup first validates port/GRH consistency, fills missing SGID attributes with a held reference, optionally resolves RoCE DMAC/hop-limit through GID/address helpers, invokes the provider create/modify operation, and then restores caller-visible AH attributes while retaining any references owned by the created AH or QP.

QP creation funnels through `create_qp()`, with special XRC target handling that opens a shared QP view and stores the real QP in the XRCD xarray. Kernel QP creation additionally initializes RDMA RW resources and sets read/write SGE limits. QP modification goes through `_ib_modify_qp()`, which resolves AH references, handles RoCE LAG transmit slave selection, masks 24-bit PSNs, optionally auto-binds counters on reset-to-init, and then calls the security/provider path. QP destruction handles shared QPs, security teardown, RDMA RW cleanup, counter unbind, provider destruction, GID reference release, use-count decrements, and restrack removal.

MR mapping helpers delegate provider-specific mapping when available, while `ib_sg_to_pages()` is a core utility that walks a DMA scatterlist prefix, enforces contiguity/page-alignment rules, calls a driver `set_page()` callback, and updates MR `iova`, `length`, and caller offset state.

Drain helpers move the QP to error state, post synthetic send/receive work requests or wait for SRQ last-WQE notification, and block until completion processing observes drain completion. Direct-poll CQs are serviced inline with `ib_process_cq_direct()`.

## Dependencies

The file depends on kernel networking, IPv4/IPv6, ethtool, security hooks, atomic/reference APIs, xarrays, completions, and RDMA core headers: `ib_verbs.h`, `ib_cache.h`, `ib_addr.h`, `ib_umem.h`, `rw.h`, and `lag.h`. Provider-specific behavior is almost entirely behind `device->ops` callbacks. It also integrates with RDMA restrack, counters, security hooks, tracepoints, GID cache functions, LAG helpers, and netdev reference management.

## Integration Points

This is a central integration layer for provider drivers and RDMA consumers. Provider drivers implement `ib_device_ops`; uverbs, kernel RDMA clients, and other core modules call these exported symbols. RoCE address handling integrates with the IP stack and neighbor/address resolution. QP, MR, PD, CQ, SRQ, WQ, XRCD, and AH objects integrate with restrack and use-count semantics so higher layers can reject teardown while dependent resources exist.

## Risks

The highest-risk areas are lifetime and reference ownership for `ib_gid_attr`, PD/CQ/SRQ/QP/MR use counts, and shared XRC QP references. RoCE AH/QP modification has multiple cleanup paths involving filled SGID attributes and LAG netdev references. QP state validation must remain synchronized with InfiniBand semantics and provider expectations. The drain helpers assume no concurrent WR posting and sufficient CQ/SQ/RQ room. `ib_sg_to_pages()` depends on exact scatterlist offsets, DMA contiguity, and driver callback behavior, so partial mapping and offset updates are easy to break.

## Test/Build Signals

Build coverage comes from RDMA core compilation and exported symbol resolution against providers and consumers. Runtime signals include provider create/destroy/modify failures, `WARN_ON_ONCE()` guards for invalid CQ/QP/MR/drain usage, tracepoints such as MR allocation/deregistration and CQ drain completion, and normal RDMA/uverbs functional tests that exercise PD, AH, QP, CQ, MR, multicast, and RoCE path setup. No standalone test harness is present in this file.
