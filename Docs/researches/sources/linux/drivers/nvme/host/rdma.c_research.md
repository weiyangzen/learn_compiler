# Research: sources/linux/drivers/nvme/host/rdma.c

## Purpose

`rdma.c` implements the NVMe over Fabrics RDMA host transport. It registers the `rdma` fabrics transport, creates controllers from fabrics options, establishes RDMA CM connections for admin and I/O queues, maps blk-mq requests to NVMe capsules and keyed SGLs, manages memory registration and protection information, processes send/receive completions, and performs reconnect/error recovery when RDMA or NVMe failures occur.

## Important APIs/Data Structures

- `struct nvme_rdma_device` wraps an RDMA `ib_device`, protection domain, reference count, list entry, and number of inline send segments.
- `struct nvme_rdma_queue` represents one RDMA queue with response ring, command capsule size, controller pointer, RDMA device, CQ, QP, CM ID, connection completion/error state, PI support, queue lock, queue size, and flags `NVME_RDMA_Q_ALLOCATED`, `NVME_RDMA_Q_LIVE`, and `NVME_RDMA_Q_TR_READY`.
- `struct nvme_rdma_request` is the blk-mq request PDU. It embeds `struct nvme_request`, tracks a memory region, command SQE, NVMe result/status, refcount for send/receive/local-invalidate completion, SGEs, registration work request, queue pointer, data and metadata SG tables, and PI signature MR use.
- `struct nvme_rdma_ctrl` embeds `struct nvme_ctrl` and owns queues, admin/I/O tag sets, reconnect/error work, async event SQE, RDMA addresses, selected RDMA device, max fast-reg pages, inline-data setting, and queue counts per hctx type.
- `nvme_rdma_mq_ops` and `nvme_rdma_admin_mq_ops` integrate with blk-mq.
- `nvme_rdma_ctrl_ops` integrates with the NVMe core as a fabrics transport.
- `nvme_rdma_transport` registers with the NVMe fabrics core and defines required/allowed connection options.
- `register_always` controls whether the driver always uses memory registration or may allocate an unsafe global rkey protection domain for contiguous regions.

## Control Flow

Module init registers an RDMA ib_client and then the NVMe fabrics transport. A user-created fabrics connection enters `nvme_rdma_create_ctrl()`, which allocates and initializes the controller, parses destination/source addresses, rejects duplicate connections unless requested, allocates queue storage, initializes the core controller, adds it to the core, moves it to `NVME_CTRL_CONNECTING`, and calls `nvme_rdma_setup_ctrl()`.

Admin queue setup allocates queue 0, resolves RDMA address/route through CM callbacks, creates CQ/QP/response ring/MR pools, allocates the async event SQE, allocates the admin tag set on first creation, connects the admin queue with a fabrics connect command, enables the controller, sets max segment and integrity limits, unquiesces admin, and finishes NVMe core initialization. I/O setup negotiates queue count, allocates each RDMA queue, allocates the I/O tag set on first creation, starts queues, and on reconnect updates blk-mq queue counts after freeze/unfreeze.

RDMA CM events drive connection establishment. Address-resolved creates RDMA queue resources and resolves route. Route-resolved sends an RDMA connection request with NVMe RDMA private data. Established posts one receive buffer per queue entry and completes `cm_done`. Rejected and address/route/connect failures complete the wait with an error. Disconnect/address-change/timewait/unexpected events trigger error recovery.

The request path starts in `nvme_rdma_queue_rq()`. It checks controller readiness, DMA-maps the command capsule, builds the NVMe command, starts the request, chooses PI signature MR when integrity and namespace PI conditions match, maps data with `nvme_rdma_map_data()`, chains a memory-registration WR if an MR is used, and posts the SEND. Data mapping builds chained SG tables, maps them for RDMA DMA, and chooses null SGL, inline capsule data, unsafe global rkey single SGL, fast-reg keyed SGL, or signature MR keyed SGL.

Completion uses two sides of the RDMA exchange. SEND completion decrements the request refcount. RECV completion validates the received NVMe completion, handles AEN command IDs specially, looks up the request by command ID, records status/result, handles remote invalidation or posts local invalidation if needed, and then decrements the refcount. When both sides are done, `nvme_rdma_complete_rq()` checks PI status if needed, unmaps RDMA data, unmaps the command capsule, and completes the block request.

Error recovery is centralized in `nvme_rdma_error_recovery()`, `nvme_rdma_error_recovery_work()`, and reconnect work. Live RDMA work-request failures, CM disconnects, bad completions, and timeouts move the controller toward resetting/connecting, teardown queues without removing tag sets, stop authentication, and either schedule reconnect based on fabrics reconnect policy or delete the controller.

## Dependencies

- RDMA core APIs from `ib_verbs`, `rdma_cm`, MR pools, CQs, QPs, CM events, DMA mapping, fast registration, local invalidation, signature MRs, and ib_client removal callbacks.
- NVMe core and fabrics helpers from `nvme.h` and `fabrics.h`, including fabrics connect commands, register accessors, queue mapping, controller state, reconnect policy, keep-alive, authentication, async events, and P2PDMA support checks.
- Linux blk-mq, blk-integrity, scatterlist, networking address parsing, workqueues, completions, mutexes, refcounts, and module infrastructure.
- Optional integrity behavior is gated by `CONFIG_BLK_DEV_INTEGRITY` checks and RDMA device `IBK_INTEGRITY_HANDOVER` capability.

## Integration Points

- NVMe fabrics userspace connects through the `rdma` transport registered in `nvmf_register_transport()`.
- The NVMe core calls `nvme_rdma_ctrl_ops` for fabrics register access, subsystem reset, async event submission, delete/stop/free, address reporting, virtual boundary, and P2PDMA support.
- The block layer calls `nvme_rdma_mq_ops` and `nvme_rdma_admin_mq_ops` for request submission, timeout, completion, hctx setup, request allocation, and polling.
- RDMA device hot-unplug integration uses `ib_client.remove` to delete controllers using a removed `ib_device`.
- Authentication and TLS-adjacent controller state is not implemented here directly, but error recovery calls `nvme_auth_stop()` and controller options are exposed through the shared fabrics/sysfs layers.

## Risks

- Request completion depends on a refcount spanning SEND, RECV, and sometimes local invalidation; missed decrements or extra completions can leak requests or complete them prematurely.
- MR lifetime is delicate. Remote invalidation must match the current rkey, and local invalidation is required when the target does not invalidate; incorrect handling risks stale rkeys or memory exposure.
- `register_always=false` enables an unsafe global rkey path for performance. This depends on protection-domain flags and should be treated as a security-sensitive transport mode.
- Queue teardown and reconnect race with CM events, CQ completions, blk-mq freeze/unfreeze, authentication work, and controller state transitions. The queue flags and locks are central to avoiding double destroy or use-after-free.
- PI signature offload mutates command PRACT bits and depends on namespace PI type, block integrity interval, and RDMA device integrity capabilities. Mismatches can surface as data-integrity errors or silent protection gaps.
- Duplicate connection detection uses fabrics address option matching and controller lists; incorrect matching can reject valid connections or allow duplicate associations.

## Test/Build Signals

- Build requires NVMe fabrics and RDMA core support; module init should successfully register both the ib_client and the `rdma` fabrics transport, and cleanup should unregister both and flush deletes.
- Connection tests should cover admin-only setup, I/O queue negotiation, write/read/poll queues, default port selection, source-address binding, TOS, rejection handling, and duplicate-connect policy.
- I/O tests should cover no-data commands, inline writes, single-SGE unsafe-rkey mode when enabled, fast-reg MR mode, metadata/PI requests, and direct CQ polling.
- Fault tests should trigger CM rejection, route/address/connect errors, RDMA disconnect, device removal, work-request failures, invalid completions, timeouts in live and non-live states, reconnect success, reconnect exhaustion, and controller deletion.
- Resource tests should verify response ring DMA lifetime, CQ/QP/MR pool cleanup, async event SQE cleanup, tag-set removal on creation failure, and no leaked RDMA device references.
