# Research: sources/linux/drivers/infiniband/sw/siw/siw_verbs.c

## Purpose
`siw_verbs.c` implements the RDMA core verbs surface for SIW. It handles user contexts, device/port/GID queries, PD/QP/CQ/MR/SRQ lifecycle, mmap registration for user-visible queues, send/receive posting, QP modification/query, CQ polling/notification, MR registration and fast-register support, and asynchronous event dispatch to RDMA core clients.

## Important APIs/Data Structures
- State mapping arrays translate between SIW QP states and RDMA core `IB_QPS_*` values.
- `siw_mmap_entry_insert()`, `siw_mmap()`, and `siw_mmap_free()` manage uverbs mmap offsets for vmalloc-backed CQ/SQ/RQ/SRQ arrays.
- Object lifecycle APIs include `siw_alloc_ucontext()`, `siw_alloc_pd()`, `siw_create_qp()`, `siw_destroy_qp()`, `siw_create_cq()`, `siw_destroy_cq()`, `siw_create_srq()`, `siw_destroy_srq()`, `siw_reg_user_mr()`, `siw_alloc_mr()`, `siw_get_dma_mr()`, and `siw_dereg_mr()`.
- Posting APIs include `siw_post_send()`, `siw_post_receive()`, and `siw_post_srq_recv()`.
- MR helpers include `siw_map_mr_sg()` and `siw_set_pbl_page()`.
- Event helpers `siw_qp_event()`, `siw_cq_event()`, `siw_srq_event()`, and `siw_port_event()` report async events.

## Control Flow
Context, PD, CQ, QP, MR, and SRQ creation increment device counters against SIW limits, allocate vmalloc/vzalloc storage, initialize locks and attributes, optionally create uverbs mmap entries, and copy response structs back to userspace. QP creation requires RC type, a send queue, valid CQs, queue sizes under SIW limits, and assigns a TX CPU. User QPs use mmap-backed queues; kernel clients use kernel-post APIs.

Posting send WRs requires RTS state and either maps kernel WRs into SQEs or rejects non-empty WR lists for user-mapped SQs. It translates IB opcodes to SIW opcodes, copies SGEs or inline data, handles flags, publishes SQE validity with a barrier, and starts TX if idle. Receive posting similarly fills RQ or SRQ entries under locks. In ERROR state, post calls can flush WRs directly for drain semantics.

MR registration pins user memory, creates an STag-backed `siw_mem`, applies user key bits, and marks it valid. Fast-register MRs allocate a PBL and become valid through later REG_MR WQEs. CQ polling reaps CQEs through `siw_reap_cqe()`, while notify requests update shared notification flags and optionally report missed entries.

## Dependencies
The file depends on RDMA core verbs/uverbs/ioctl APIs, vmalloc mmap helpers, Linux uaccess/xarray support, netdevice speed/MTU helpers, address configuration, SIW memory helpers, SIW QP helpers, and SIW ABI request/response structures.

## Integration Points
`siw_main.c` registers these functions in `ib_device_ops`. `siw_qp.c` implements the QP state machine and completion producers used here. `siw_qp_tx.c` consumes SQEs posted here. `siw_qp_rx.c` consumes RQ/SRQ entries posted here. `siw_mem.c` backs all MR operations. User libraries depend on the mmap keys and response structs returned here.

## Risks
Userspace mmap queues require strict size, offset, and lifetime handling; removing mmap entries before freeing vmalloc memory is required. Queue valid flags are shared with userspace or kernel producers/consumers, so barriers are critical. Resource counters must decrement on all failure paths. User and kernel QP paths intentionally differ; accidentally accepting kernel WRs for user-mapped queues or vice versa can corrupt queues. MR registration must clean up pinned memory and xarray entries on every error. Some unsupported verbs return `-EOPNOTSUPP`, and callers must not assume InfiniBand-only features exist for iWARP.

## Test/Build Signals
Build signals include `ib_device_ops` signature compatibility and ABI struct availability. Runtime signals include ucontext allocation responses, QP/CQ/SRQ mmap and destroy, kernel send/recv posting, userspace queue polling, QP modify/query, CQ notify and missed events, user MR registration/deregistration, fast-register/map_mr_sg/local invalidate, DMA MR behavior, resource-limit failures, and drain behavior when QPs enter ERROR.
