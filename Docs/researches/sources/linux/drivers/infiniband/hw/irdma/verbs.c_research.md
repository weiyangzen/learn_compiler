# Research: sources/linux/drivers/infiniband/hw/irdma/verbs.c

## Purpose

`verbs.c` implements the irdma driver's RDMA core verbs interface. It binds irdma device, context, PD, QP, CQ, SRQ, MR/MW, AH, multicast, posting, polling, statistics, and registration logic into `struct ib_device_ops`. The file supports both RoCE and iWARP modes, kernel and user-mode objects, legacy Gen1 ABI compatibility, and newer Gen3 features such as memory windows, SRQs, timestamps, atomics, and virtual-channel vport handling.

## Important APIs/Data Structures

- Device/port APIs: `irdma_query_device()`, `irdma_query_port()`, `irdma_get_dev_fw_str()`, `irdma_alloc_hw_port_stats()`, `irdma_get_hw_stats()`, `irdma_port_ibevent()`, `irdma_ib_register_device()`, `irdma_ib_unregister_device()`, and `irdma_ib_dealloc_device()`.
- Ucontext/mmap APIs: `irdma_alloc_ucontext()`, `irdma_dealloc_ucontext()`, `irdma_mmap()`, `irdma_mmap_legacy()`, `irdma_user_mmap_entry_insert()`, and `irdma_mmap_free()`.
- PD/QP/CQ/SRQ APIs: `irdma_alloc_pd()`, `irdma_dealloc_pd()`, `irdma_create_qp()`, `irdma_destroy_qp()`, `irdma_modify_qp_roce()`, `irdma_modify_qp()`, `irdma_query_qp()`, `irdma_create_cq()`, `irdma_resize_cq()`, `irdma_destroy_cq()`, `irdma_create_srq()`, `irdma_modify_srq()`, `irdma_destroy_srq()`, and `irdma_query_srq()`.
- MR/MW APIs: `irdma_alloc_mw()`, `irdma_dealloc_mw()`, `irdma_alloc_mr()`, `irdma_map_mr_sg()`, `irdma_reg_user_mr()`, `irdma_reg_user_mr_dmabuf()`, `irdma_rereg_user_mr()`, `irdma_dereg_mr()`, `irdma_get_dma_mr()`, and exported `irdma_reg_phys_mr()`.
- Work request APIs: `irdma_post_send()`, `irdma_post_recv()`, `irdma_post_srq_recv()`, `irdma_poll_cq()`, and `irdma_req_notify_cq()`.
- RoCE multicast/AH APIs: `irdma_attach_mcast()`, `irdma_detach_mcast()`, `irdma_create_ah()`, `irdma_create_user_ah()`, `irdma_destroy_ah()`, `irdma_query_ah()`, and helper `irdma_mcast_mac()`.
- Operation tables: `irdma_dev_ops`, `irdma_roce_dev_ops`, `irdma_iw_dev_ops`, `irdma_gen1_dev_ops`, and `irdma_gen3_dev_ops`.

## Control Flow

Device registration starts in `irdma_ib_register_device()`. It initializes RoCE or iWARP identity, installs common ops, conditionally overlays Gen1 and Gen3 ops, binds the netdev, registers with RDMA core, marks link state active, and dispatches a port event. Unregister reverses the visible RDMA state; deallocation tears down runtime/control hardware and virtual-channel workqueue state for non-vports.

User context allocation validates ABI version and requested capability bits. Legacy Gen1 clients receive a compact response and hard-coded mmap behavior. Modern clients get an RDMA mmap entry for the doorbell page, raw hardware attributes, and per-context lists used to hand off registered queue memory for CQ/QP/SRQ creation.

QP creation validates attributes, allocates QP IDs or Gen3 GSI vport resources, allocates Q2/context memory, initializes kernel or user queue backing memory, initializes `irdma_sc_qp`, fills RoCE or iWARP host context, creates the hardware QP through CQP, stores the QP in `rf->qp_table`, and returns actual queue sizes to userspace. User-mode QPs obtain queue memory from pre-registered `irdma_pbl` entries; kernel-mode QPs allocate coherent queue memory and WRID arrays.

QP modification has separate RoCE and iWARP state machines. The RoCE path maps IB AV/GRH attributes into UDP/RoCE offload state, resolves VLAN priority and ARP index, manages work-scheduler QoS, validates atomics/read limits, updates context, issues hardware modify commands, waits for suspend when entering SQD, flushes on error-like states, and optionally returns push-page mmap keys. The iWARP path coordinates with CM state, TCP/iWARP hardware states, close timers, terminate timers, and optional push-page allocation.

CQ creation allocates CQ IDs, validates flags, builds user or kernel memory mappings, initializes `irdma_sc_cq`, creates the hardware CQ, returns CQ metadata to userspace, and publishes the CQ table entry with release ordering. CQ resize submits a CQ modify CQP command, preserves old CQ buffers on `resize_list`, and later frees old buffers after polling confirms resize completion.

SRQ creation is available through Gen3 ops. It validates feature support, computes depth and WQE shift, obtains user PBLE-backed memory or kernel coherent memory, initializes `irdma_sc_srq`, creates it through CQP, and returns SRQ ID/size.

MR registration paths split by registration type. Queue memory registrations (`QP`, `CQ`, `SRQ`) build PBLE/physical mappings and enqueue `irdma_pbl` descriptors on the ucontext list for later object creation. Normal memory registrations allocate an STag, build PBLEs when needed, and submit `IRDMA_OP_MR_REG_NON_SHARED`. Dmabuf registration uses revocable pinned dmabuf umem and invalidates hardware on revoke. Reregistration first deregisters hardware and then updates translation, PD, or access rights while preserving or replacing resources as required.

Posting send WRs translates IB opcodes into irdma UK operations for send, send-with-imm, send-with-invalidate, RDMA read/write, atomics, local invalidate, and fast-register. Posting receive WRs fills normal RQ or SRQ rings. Polling first drains old resized CQ buffers, then current CQEs, then software-generated flush completions. Completion processing maps internal status/opcodes into `struct ib_wc`, including immediate data, VLAN/SMAC, invalidate keys, UD source QP, and network header type.

RoCE multicast attach/detach maps GIDs to IPv4/IPv6 addresses and multicast MACs, maintains a multicast group list under `rf->qh_list_lock`, allocates group context memory, and issues MC create/modify/destroy CQP commands. AH setup converts RDMA AH attributes into irdma AH info, resolves source/destination IPs, loopback/multicast state, VLAN priority, ARP index, and hardware AH allocation. User AHs are cached by destination-IP-derived hash and reference counted.

## Dependencies

- Includes `main.h`, which provides driver objects, conversion helpers, ABI structs, hardware shared-code interfaces, CQP wrappers, CM functions, and constants.
- Relies on RDMA core: `ib_device_ops`, uverbs `ib_udata`, mmap helpers, `ib_umem`, dmabuf umem revoke APIs, `ib_modify_qp_is_ok()`, `rdma_read_gid_l2_fields()`, `rdma_gid2ip()`, `rdma_get_udp_sport()`, and hardware stats APIs.
- Uses Linux kernel DMA, PCI, netdev, VLAN, hash table, workqueue, spinlock, waitqueue, completion, refcount, and memory allocation primitives.
- Uses lower-level irdma UK/shared-code functions such as `irdma_sc_qp_init()`, `irdma_sc_cq_init()`, `irdma_sc_srq_init()`, `irdma_sc_qp_setctx_roce()`, `irdma_sc_qp_setctx()`, `irdma_uk_*` post/poll helpers, PBLE allocation helpers, and many CQP wrappers from `utils.c`.
- Integrates with virtual channel through `irdma_vchnl_req_add_vport()` and `irdma_vchnl_req_del_vport()` for Gen3 GSI resources.

## Integration Points

- This file is the primary integration point with RDMA core through `ib_set_device_ops()` and object-size registration macros.
- `utils.c` provides CQP submission, resource free, flush-completion, stats gather, AH CQP, and multicast MAC helpers used here.
- CM/iWARP connection code is reached through iWARP ops (`irdma_accept`, `irdma_connect`, `irdma_create_listen`, `irdma_reject`) and QP modify close/disconnect calls.
- Userspace ABI integration occurs through `irdma_alloc_ucontext_req/resp`, `irdma_create_qp_req/resp`, `irdma_create_cq_req/resp`, `irdma_mem_reg_req`, `irdma_modify_qp_req/resp`, and related udata copies.
- Hardware tables in `struct irdma_pci_f` (`qp_table`, `cq_table`, resource bitmaps, AH hash, multicast list) are populated and consumed here.
- RoCE path integrates with netdev/VLAN/GID infrastructure and ARP management.

## Risks

- Error unwinding in create paths spans resource IDs, DMA memory, PBLEs, vports, work-scheduler nodes, and CQP-created hardware objects; missing one cleanup step can leak scarce hardware resources.
- User ABI compatibility is complex: legacy Gen1 mode, raw attributes, queue memory handoff lists, and mmap keys must remain synchronized with userspace providers.
- QP state transitions are protocol-specific. RoCE and iWARP use different state checks, hardware flags, close behavior, and flush rules; regressions can break disconnect semantics or leave QPs stuck.
- CQ resize keeps old buffers until polling observes completion. Incorrect list processing can free memory still visible to hardware or leak old buffers.
- MR/dmabuf revoke and reregistration paths require careful serialization. Revalidating a revoked dmabuf MR without translation replacement is explicitly blocked.
- AH caching stores cloned AHs in a hash table and mixes parent reference counts with per-object destroy behavior; incorrect refcount handling could double destroy or leak AH IDs.
- `irdma_post_send()` assumes valid SG counts and feature flags for each opcode; feature gating for atomics and immediate operations must match hardware capabilities.

## Test/Build Signals

- Compile coverage should include RoCE-only, iWARP-only, Gen1 compatibility, Gen2, and Gen3 feature combinations.
- Uverbs tests should cover context allocation, mmap, PD/QP/CQ/SRQ create/destroy, CQ resize, MR/MW allocation, dmabuf registration/revoke, reregistration, AH creation, and multicast attach/detach.
- Traffic tests should exercise RC send/recv, RDMA read/write, immediate data, invalidation, atomics when supported, SRQ receive, QP error/flush handling, and CQ notification/report-missed-events behavior.
- Device lifecycle signals include successful `ib_register_device()`, port active/error events, hardware stat reads, CQP operation logs, and absence of leaked resource IDs after teardown.
- No dedicated unit tests are present in this file; validation is by kernel build, RDMA core/uverbs conformance, and hardware runtime tests.
