# Research: sources/linux/drivers/infiniband/hw/ocrdma/ocrdma_verbs.c

## Purpose
`ocrdma_verbs.c` is the main RDMA verbs implementation for the Emulex/OneConnect RoCE adapter. It translates ib_core object operations into OCRDMA hardware resource management: device and port queries, user contexts and mmap, PD/CQ/QP/SRQ lifecycle, memory registration, send/receive posting, CQ polling, and CQ arming.

## Important APIs/Data Structures
- Public verbs exported through `ocrdma_verbs.h`: `ocrdma_query_device`, `ocrdma_query_port`, `ocrdma_alloc_ucontext`, `ocrdma_alloc_pd`, `ocrdma_create_cq`, `ocrdma_create_qp`, `ocrdma_modify_qp`, `ocrdma_destroy_qp`, `ocrdma_create_srq`, `ocrdma_post_send`, `ocrdma_post_recv`, `ocrdma_post_srq_recv`, `ocrdma_poll_cq`, `ocrdma_arm_cq`, `ocrdma_dereg_mr`, and `ocrdma_map_mr_sg`.
- Core driver objects used throughout include `struct ocrdma_dev`, `struct ocrdma_ucontext`, `struct ocrdma_pd`, `struct ocrdma_cq`, `struct ocrdma_qp`, `struct ocrdma_srq`, `struct ocrdma_mr`, `struct ocrdma_qp_hwq_info`, `struct ocrdma_cqe`, and OCRDMA WQE/PBE/PBL hardware formats.
- Internal helpers manage mmap bookkeeping (`ocrdma_add_mmap`, `ocrdma_del_mmap`, `ocrdma_search_mmap`), PD bitmap allocation, CQ/QP/SRQ copy-to-user response payloads, PBL construction, WQE construction, software ring producer/consumer movement, CQE status conversion, and flushed/error CQE handling.

## Control Flow
- Device setup paths answer ib_core queries by copying cached device capabilities and live link state into `ib_device_attr` and `ib_port_attr`.
- User context allocation reserves a default PD/DPP resources, initializes mmap state, returns doorbell/DPP information to userspace, and later releases those resources during deallocation.
- PD, CQ, QP, SRQ, and MR creation functions validate ib_core attributes, allocate software shadow state and DMA/PBL resources, issue OCRDMA hardware commands, publish userspace response data when needed, and unwind partial allocations on error.
- Send and receive posting runs under QP/SRQ locks, validates QP state and queue capacity, builds OCRDMA WQEs for SEND, RDMA WRITE/READ, inline data, fast-register, receive, or SRQ receive operations, records WR IDs in shadow arrays, advances producers, and rings the appropriate doorbell.
- CQ polling consumes hardware CQEs, maps OCRDMA completion and error codes into `ib_wc`, advances queue consumers, handles receive/send/SRQ variants, synthesizes flushed completions for QPs on flush lists, and changes CQ phase when wrapping.
- QP destruction removes the QP from lookup/flush state, drains or discards completions, destroys hardware objects, frees WR shadow tables, and releases queue/PBL resources.

## Dependencies
- Depends on ib_core and uverbs types such as `ib_device`, `ib_ucontext`, `ib_pd`, `ib_cq`, `ib_qp`, `ib_srq`, `ib_mr`, `ib_wc`, `ib_send_wr`, `ib_recv_wr`, `ib_udata`, and mmap VMAs.
- Calls hardware-command helpers and hardware layout definitions from the OCRDMA driver stack, including QP/CQ/SRQ/MR create/modify/destroy commands and SLI WQE/CQE/PBL formats.
- Uses kernel primitives for DMA memory, spinlocks, mutex/list management, bitmap allocation, endian conversion, page-size encoding, scatterlists, and copy-to/from-user via uverbs helpers.

## Integration Points
- This file is the implementation behind the OCRDMA provider's `ib_device_ops` registrations in the driver main path.
- Userspace ABI integration occurs through ucontext/PD/CQ/QP/SRQ response copies and mmap entries for doorbells, DPP windows, and queue memory.
- Completion integration is split between interrupt-side CQ event delivery elsewhere and polling/arming logic here.
- UD/GSI send helpers integrate with address handles and GRH/DETH/BTH formatting to build management datagrams.
- MR registration and fast-register code bridges ib_core memory APIs to OCRDMA PBL tables and hardware lkeys/rkeys.

## Risks
- Ring accounting is subtle: producer/consumer wrap, WQE sizes, CQ phase bits, and shadow WR ID tables must stay synchronized with hardware or completions can be lost or attributed to the wrong WR.
- Error and flush paths touch QP, CQ, and SRQ lists under multiple locks; races during destroy, poll, and async error handling are the main maintenance risk.
- Userspace mmap bookkeeping must reject stale or unauthorized physical offsets and remove mappings on every cleanup path.
- Inline send and PBL construction depend on exact hardware limits and page-size encoding; off-by-one or alignment mistakes can corrupt WQEs.
- CQ polling has many hardware status translations, so new firmware status values require careful mapping to ib_wc semantics.

## Test/Build Signals
- Build signal: compile the OCRDMA provider with `CONFIG_INFINIBAND_OCRDMA` and exercise warnings around pointer casts, endian conversions, DMA APIs, and uverbs prototype compatibility.
- Runtime smoke: load the driver, register an RDMA device, query device/port/PKey, allocate/deallocate context, PD, CQ, QP, SRQ, and MR objects.
- Data-path tests should post send/recv/SRQ WRs, poll successful and error completions, resize/arm CQs, destroy QPs with outstanding WRs, and verify flushed completions.
- Userspace tests should mmap doorbell/DPP regions, register memory from scatterlists, and verify cleanup after failed create paths.
