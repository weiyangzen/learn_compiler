# Research: sources/linux/drivers/infiniband/hw/ionic/ionic_controlpath.c

## Purpose

`ionic_controlpath.c` implements the Ionic RDMA verbs control path: user contexts, mmap, PDs, AHs, MRs/MWs, CQs, QPs, QP state transitions, CMB/doorbell mapping, page-table setup, flush/reset handling, and admin-command wrappers for hardware resource creation/destruction/query.

## Important APIs/Data Structures

- User context and mmap APIs: `ionic_alloc_ucontext()`, `ionic_dealloc_ucontext()`, `ionic_mmap()`, `ionic_mmap_free()`, and `ionic_mmap_entry_insert()`.
- PD APIs: `ionic_alloc_pd()` and `ionic_dealloc_pd()`.
- AH APIs: `ionic_create_ah()`, `ionic_query_ah()`, `ionic_destroy_ah()`, plus `ionic_build_hdr()` and `ionic_set_ah_attr()`.
- MR/MW APIs: `ionic_get_dma_mr()`, `ionic_reg_user_mr()`, `ionic_reg_user_mr_dmabuf()`, `ionic_dereg_mr()`, `ionic_alloc_mr()`, `ionic_map_mr_sg()`, `ionic_alloc_mw()`, and `ionic_dealloc_mw()`.
- CQ APIs: `ionic_create_cq_common()`, `ionic_destroy_cq_common()`, `ionic_create_cq()`, and `ionic_destroy_cq()`.
- QP APIs: `ionic_create_qp()`, `ionic_modify_qp()`, `ionic_query_qp()`, `ionic_destroy_qp()`, `ionic_flush_qp()`, and `ionic_notify_flush_cq()`.
- Resource-ID helpers allocate and release PDID, AHID, MRID, QPID, CQID, and DBID values from `ionic_resid` pools.
- Queue descriptors (`struct ionic_qdesc`), page-table buffers (`struct ionic_tbl_buf`), CQs (`struct ionic_cq`), QPs (`struct ionic_qp`), MRs (`struct ionic_mr`), and contexts (`struct ionic_ctx`) are central data structures.

## Control Flow

User context allocation validates the userspace request, allocates a DBID, inserts a doorbell mmap entry, returns page/queue/opcode/capability data, and frees DBID/mmap state on response-copy failure. `ionic_mmap()` looks up the RDMA mmap entry, chooses write-combining or noncached page protection, maps IO pages, and releases the entry reference.

AH creation allocates an AHID, builds a RoCEv2 Ethernet/IP/UDP header template from GRH and L2 fields, DMA maps the template, posts a CREATE_AH admin WR, and returns AHID to userspace. Destroy posts DESTROY_AH and always releases host AHID only after the admin path accepts teardown.

MR registration allocates an MRID, pins user or dmabuf memory, chooses a supported page size, initializes a page table, posts CREATE_MR, then unbuffers the temporary page table. Deregistration destroys the hardware MR if created, releases page-table/user-memory state, returns the MRID, and frees the MR. Fast MR allocation creates an initially empty physical MR; `ionic_map_mr_sg()` later fills the page table from a scatterlist.

CQ creation may create one CQ per selected UDMA. `ionic_create_cq_common()` validates either user-provided queue descriptors or allocates kernel queue memory, initializes a page table, kref/completion, and xarray entry. `ionic_create_cq()` then posts CREATE_CQ for each selected UDMA and returns CQIDs/mask to userspace. Destroy walks all selected UDMAs in reverse and destroys hardware plus host state.

QP creation validates type and UDMA mask compatibility with selected CQs, allocates QPID and optional AHID/header storage, initializes SQ/RQ queues from user descriptors or kernel queue memory, optionally places queues in CMB/expdb memory, initializes page tables, posts CREATE_QP, sets up user CMB mmap responses, stores the QP in the xarray, updates returned capabilities, and links CQ tracking nodes. Error paths remove mmap entries, destroy hardware QP, unbuffer page tables, destroy queues, return AHID/QPID, and free header memory.

QP modification validates state transitions and unprivileged qkey restrictions, posts MODIFY_QP with access flags, PSNs, retry/MTU, atomics, and optional address-vector header DMA. On transition to ERR it marks SQ/RQ flush state and notifies CQs; on RESET it cleans CQEs and resets queue indices/metadata. Query allocates DMA result buffers, posts QUERY_QP, translates device fields back to RDMA attributes, and reconstructs AH attributes when requested.

## Dependencies

This file depends on RDMA core verbs/uverbs, RDMA address and GID helpers, Ionic firmware command definitions, queue helpers, page-table helpers, CMB allocation helpers, base Ionic API headers, admin posting/waiting from `ionic_admin.c`, xarray/kref/completion primitives, DMA mapping APIs, and packet header helpers such as `ib_ud_header_init()` and `ib_ud_header_pack()`.

## Integration Points

The IB device implementation registers these callbacks from Ionic device setup code outside this file. `ionic_admin.c` calls `ionic_create_cq_common()` for admin CQs and calls `ionic_flush_qp()` / `ionic_notify_flush_cq()` during fatal admin reset. Datapath code consumes the queue, metadata, flush, and CQ lists initialized here. Hardware statistics and resource IDs are anchored in `struct ionic_ibdev` shared with other Ionic files.

## Risks

- Userspace queue descriptors must be page-aligned, correctly sized, and match mask/depth/stride; validation failures must release any already allocated IDs.
- Multi-UDMA CQ/QP creation has many partial-failure paths that must destroy only the successfully created per-UDMA objects.
- CMB and expdb placement is feature-sensitive; required CMB requests fail by clearing placement, which must be visible to userspace.
- QP state transitions combine RDMA core validation with device admin commands; host flush/reset state must stay synchronized with hardware state.
- DMA-mapped header/query buffers must be unmapped on all error paths.
- The local source snapshot shows suspicious duplicated fragments in several functions, including a duplicated `struct ionic_pd *pd` parameter, duplicated debug/lock lines, and repeated conditional text; these are compile/build risks if present in the real file.

## Test/Build Signals

Build should cover user and kernel verbs, dmabuf MR support, multi-UDMA masks, CMB/expdb flags, and all admin opcode structures. Runtime validation should include ucontext mmap, PD/AH/MR/MW/CQ/QP create-query-modify-destroy cycles, dmabuf and normal user MR registration, fast MR scatterlist mapping, CMB mmap responses, QP ERR/RESET flushing, CQ cleanup, and teardown after admin kill. Compile warnings or syntax errors around duplicated local-source fragments are high-priority signals.
