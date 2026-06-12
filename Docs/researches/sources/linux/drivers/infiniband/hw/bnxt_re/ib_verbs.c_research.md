# Research: sources/linux/drivers/infiniband/hw/bnxt_re/ib_verbs.c

## Purpose
`ib_verbs.c` is the main RDMA verbs implementation for `bnxt_re`. It translates RDMA core operations into qplib firmware/resource operations for device queries, port/GID management, PD/AH/QP/SRQ/CQ lifecycle, work request posting, completion polling, memory registration, userspace mmap, flow steering, and PMA MAD handling.

## Important APIs/Data Structures
- Public verbs callbacks include `bnxt_re_query_device()`, `bnxt_re_query_port()`, `bnxt_re_alloc_pd()`, `bnxt_re_create_qp()`, `bnxt_re_modify_qp()`, `bnxt_re_post_send()`, `bnxt_re_poll_cq()`, `bnxt_re_reg_user_mr()`, `bnxt_re_alloc_ucontext()`, `bnxt_re_mmap()`, and `bnxt_re_process_mad()`.
- Driver wrappers from `ib_verbs.h` include `bnxt_re_pd`, `bnxt_re_ah`, `bnxt_re_qp`, `bnxt_re_srq`, `bnxt_re_cq`, `bnxt_re_mr`, `bnxt_re_mw`, `bnxt_re_ucontext`, and `bnxt_re_user_mmap_entry`.
- Helpers translate IB access flags, QP access flags, QP types/states, MTUs, network header types, WQE layouts, CQE statuses, and SGEs into qplib forms.
- QP1 handling uses `bnxt_re_gsi_context`, a shadow QP/AH, and `bnxt_re_sqp_entries` to loop raw QP1 packets back through a UD shadow QP for MAD-layer-compatible completions.

## Control Flow
Device and port queries copy firmware-derived `rdev->dev_attr` limits into RDMA core attributes, report Ethernet link state/MTU, expose a single full P_Key, and manage SGID add/delete through qplib with reference-counted `bnxt_re_gid_ctx` objects. PD allocation creates a firmware PD, optionally allocates user DPI/mmap entries, and creates a legacy kernel fence MR/MW for older chips. AH creation requires GRH, maps SGID context and network type, creates qplib AH, and writes AVID to the user shared page when applicable.

QP creation validates caps, initializes qplib QP fields, chooses static or variable WQE mode, maps user SQ/RQ memory when present, allocates hardware queues, creates qplib QPs, handles legacy GSI QP1 plus shadow QP setup, adds RawEth unique GID for mirror use, links the QP into `rdev->qp_list`, updates counters, and adds debugfs QP info. QP modify validates state transitions, fills qplib modify masks for state/access/AV/MTU/timers/PSNs/atomic depths/rate limits/caps/destination QPN, calls firmware, and mirrors selected changes to the shadow GSI QP. QP destroy removes debugfs state, flushes/destroys/free resources, tears down GSI shadow state or RawEth unique GID, releases umems, updates counters, and synchronizes notification queues.

SRQ and CQ creation validate limits, set WQE/CQE sizes, map user memory when applicable, create qplib resources, support toggle-page bookkeeping, and update counters. Send posting locks the SQ, builds qplib WQEs for send/RDMA/atomic/local-invalidate/register-MR operations, handles inline payloads and QP1 packet header construction, posts to qplib, rings the send doorbell, and applies a legacy UD stall workaround. Receive posting locks the RQ, builds receive WQEs, handles legacy GSI shadow receive buffer mapping, batches receive doorbells, and returns the first bad WR on failure.

CQ polling skips user CQs except to complete resize, polls qplib CQEs into a kernel buffer, sends phantom fence WQEs when requested, consumes flush-list CQEs, maps request/response statuses to `ib_wc`, handles raw QP1 receive loopback through the shadow QP, reports VLAN/network header metadata, and returns the number of completions filled. Memory registration paths allocate DMA MR, FRMR, MW, normal user MR, or dma-buf-backed user MR; all route through qplib MRW allocation/registration and track resource counters. Ucontext allocation negotiates ABI and capability masks, creates a shared page mmap entry, reports chip/device properties, and records pow2/variable-WQE support. `bnxt_re_mmap()` maps doorbells, shared pages, DBR pages, and toggle pages using RDMA mmap entries. MAD processing handles performance-management class port info and counter attributes via `hw_counters.c`.

## Dependencies
The file depends on RDMA core verbs, uverbs, umem, GID/cache, MAD/PMA, and mmap APIs; Linux netdevice, PCI, VLAN, IP, and hashtable helpers; local firmware HSI definitions; qplib resource, firmware, fast-path, and RCFW APIs; `bnxt_re.h`; `debugfs.h`; and ABI structures from `rdma/bnxt_re-abi.h`.

## Integration Points
This file supplies most callbacks registered by the driver with RDMA core. It integrates with qplib for all hardware resources, with netdev state for port and RoCE addressing, with debugfs for QP visibility, with hw counters for PMA MADs, with userspace ABI structures for uverbs responses, and with HWRM VNIC helpers for sniffer flow creation.

## Risks
- Many failure paths span firmware resources, umems, mmap entries, debugfs files, and counters; leaks or counter drift are the main lifecycle risk.
- User-resource paths must validate ABI masks, page sizes, and queue depths precisely to avoid firmware programming invalid user memory.
- QP1/shadow-QP packet reconstruction depends on exact header sizes, CQE metadata, VLAN validation, and loopback offset handling.
- Lock ordering across SQ/RQ/CQ locks, QP list mutex, NQ load lock, and device removal must remain consistent.
- Feature gates depend on chip generation and firmware capability bits; enabling P5/P7-only behavior on older chips can break WQE/CQE formats.

## Test/Build Signals
Build coverage should compile the full `bnxt_re` module with RDMA/uverbs ABI definitions. Runtime signals include `ibv_devinfo`, user PD/CQ/QP creation, RC and UD traffic, QP1 MAD traffic, SRQ posting, CQ resize, MR registration and fast registration, dma-buf MR registration, mmap of doorbells/shared/toggle pages, hardware counter and PMA queries, RawEth mirror flow setup, and clean teardown under error and device-removal paths.
