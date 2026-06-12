# Research: sources/linux/drivers/infiniband/hw/erdma/erdma_verbs.c

## Purpose

`erdma_verbs.c` implements the main RDMA core verbs for the ERDMA provider. It translates ib_core objects and user ABI requests into ERDMA command queue operations for device query, port query, protection domains, queue pairs, completion queues, memory registration, user mmap doorbells, RoCEv2 GID/P_Key operations, MTU events, and hardware statistics.

The file also owns provider-side resource allocation helpers such as bitmap-index allocation, xarray QP/CQ registration, user memory translation table construction, doorbell-record page pinning, and kernel QP/CQ DMA buffer allocation.

## Important APIs and Data Structures

- Public verbs exported through `erdma_verbs.h`: `erdma_query_device`, `erdma_query_port`, `erdma_alloc_pd`, `erdma_create_qp`, `erdma_modify_qp`, `erdma_query_qp`, `erdma_destroy_qp`, `erdma_create_cq`, `erdma_destroy_cq`, `erdma_reg_user_mr`, `erdma_get_dma_mr`, `erdma_ib_alloc_mr`, `erdma_map_mr_sg`, `erdma_dereg_mr`, `erdma_alloc_ucontext`, `erdma_mmap`, stats, GID, and P_Key helpers.
- Command helpers: `create_qp_cmd`, `create_cq_cmd`, `regmr_cmd`, `erdma_set_gid`, and `erdma_query_hw_stats` populate hardware command structures and call `erdma_post_cmd_wait`.
- Resource helpers: `erdma_alloc_idx` and `erdma_free_idx` manage bitmap-backed resource IDs; QPs and CQs are registered in `dev->qp_xa` and `dev->cq_xa`.
- Memory translation structures: `struct erdma_mem` records pinned `ib_umem`, MTT pointer, page size, offset, page count, virtual address, and length; `struct erdma_mtt` may be continuous DMA memory or a scatter/hierarchical vmalloc-backed MTT.
- User doorbell state: `erdma_map_user_dbrecords` pins and refcounts one user page per doorbell-record page in `erdma_ucontext::dbrecords_page_list`.
- Protocol-specific QP state mapping tables translate between `enum ib_qp_state` and ERDMA iWARP/RoCEv2 state enums.

## Control Flow

Device and port queries are straightforward projections from `dev->attrs`, PCI information, and the backing netdevice. iWARP reports one GID and iWARP core capabilities, while RoCEv2 reports RoCE UDP encapsulation, P_Key table length, and IP GID support.

QP creation validates requested capabilities and QP type, allocates a QPN through xarray, rounds SQ/RQ sizes to powers of two, initializes either user memory mappings or kernel DMA buffers, initializes software state, and posts `CMDQ_OPCODE_CREATE_QP`. User QPs consume ABI inputs for queue buffer VA/length and doorbell-record VA, then return queue sizes, QP ID, and RQ offset.

CQ creation similarly allocates a CQN, initializes user or kernel CQ storage, returns user-visible CQ metadata when needed, then posts `CMDQ_OPCODE_CREATE_CQ`. Destroy paths post destroy commands first, then release DMA/user-memory resources and erase xarray entries.

Memory registration flows through `get_mtt_entries`, which pins user memory, chooses an RDMA page size, creates an MTT, and fills bottom-level DMA addresses. `regmr_cmd` decides whether entries can be inlined, need a continuous one-level MTT, or need hierarchical scatter MTT metadata. Deregistration posts `CMDQ_OPCODE_DEREG_MR`, frees the STAG index, releases MTT/umem resources, and frees the MR.

QP modification takes `state_lock`, validates standard ib_core attributes and RoCEv2 transition rules, builds protocol-specific ERDMA modify parameters, and calls the iWARP or RoCEv2 state modification helper implemented elsewhere. Query QP returns cached attributes and, for RoCEv2, queries hardware for PSNs, state, and draining status.

User-context allocation limits total contexts, allocates or maps doorbell resources, inserts three mmap entries for SQ/RQ/CQ doorbell pages, and returns mmap offsets to userspace. `erdma_mmap` resolves those entries and maps device IO with noncached protections.

## Dependencies

This file depends on RDMA core APIs (`ib_umem_get`, `rdma_user_mmap_entry_insert`, `ib_copy_to_udata`, QP transition validation, GID attributes, hardware stats), Linux DMA and vmalloc APIs, xarray, bitmaps, workqueues, timers indirectly through delayed work, PCI/netdevice helpers, and ERDMA-private headers and command definitions from `erdma.h`, `erdma_cm.h`, and `erdma_verbs.h`.

The file calls provider functions not defined here, including `erdma_modify_qp_state_iwarp`, `erdma_modify_qp_state_rocev2`, `erdma_qp_get`, `erdma_qp_put`, `erdma_cep_put`, `erdma_post_cmd_wait`, and command field macros.

## Integration Points

The ib_device ops table elsewhere wires these functions into ib_core. User ABI structures from `<rdma/erdma-abi.h>` define create-QP/CQ and alloc-context request/response formats. Command queue requests integrate with ERDMA firmware/hardware. Xarray QP/CQ lookup supports completion, async, and send/receive paths in other ERDMA files. CM integration is visible through `qp->cep` and iWARP LLP close/drop declarations.

RoCEv2 integration includes GID add/delete commands, AH attribute conversion, UDP source-port derivation, and P_Key queries. Netdevice integration provides MTU, link state, speed, sys image GUID, and port events.

## Risks

- Resource unwinding is complex. QP, CQ, MR, and user-context setup have multiple partial initialization states; future edits must preserve exact reverse-order cleanup.
- `alloc_db_resources` assigns `ctx->cdb` from `rdb_off` and `ctx->rdb` from `cdb_off`, which looks counterintuitive and should be treated cautiously because it may reflect a hardware ABI quirk or a latent swap bug.
- Hierarchical MTT creation supports a maximum convergence depth of three; very large or fragmented registrations can fail with `-ENOMEM`.
- User doorbell-record pages are shared by VA page and refcounted under a mutex. Any caller that skips unmap on failure or destroy can leak pinned user pages.
- QP/CQ IDs start at one and max attributes subtract one from device maximums; off-by-one changes can expose reserved ID zero or GSI QPN conflicts.
- Dynamic protocol behavior means changes must preserve both iWARP and RoCEv2 paths. iWARP only accepts RC QPs, while RoCEv2 also accepts UD/GSI.

## Test and Build Signals

- Build signal: this file requires kernel RDMA, PCI, DMA mapping, xarray, and ERDMA command definitions to compile; warnings around uninitialized command fields should be checked because command structs are often stack allocated.
- Functional smoke tests should exercise user and kernel CQ/QP creation/destruction, MR registration/deregistration, DMA MR allocation, fast-reg MR allocation and mapping, ucontext mmap offsets, and RoCEv2 GID add/delete.
- Error-path tests should inject failures after xarray allocation, after MTT creation, after doorbell page mapping, and after command posting to validate cleanup.
- Runtime signals include command queue return codes, `ibdev_dbg` MTT messages, hardware stats magic validation, QP state transitions, and absence of leaked umem/DMA mappings after destroy paths.
