# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_hw_v2.c

## Purpose

`hns_roce_hw_v2.c` is the hardware-version-specific backend for Huawei/Hisilicon HNS RoCE v2/v3 PCI functions. It connects the generic HNS RoCE core to the HNAE3 NIC client layer, programs hardware command queues and mailbox commands, implements RDMA verbs entry points for QPs/CQs/SRQs, manages HEM/base-address tables, handles interrupts and reset notifications, and registers the RoCE client module.

The file is intentionally broad: it owns low-level send/receive WQE formatting, CQE decoding, QP state transitions, profile/capability discovery, memory-region context formatting, EQ setup, abnormal/ECC recovery, bond commands, and hnae3 lifecycle glue.

## Important APIs and Data Structures

- Verbs ops exposed through `hns_roce_v2_dev_ops`: `post_send`, `post_recv`, `poll_cq`, `req_notify_cq`, `modify_cq`, `query_qp`, `destroy_qp`, `drain_sq`, and `drain_rq`.
- SRQ verbs ops exposed through `hns_roce_v2_dev_srq_ops`: `post_srq_recv`, `modify_srq`, and `query_srq`.
- Hardware callback table `hns_roce_hw_v2` supplies the generic core with CMQ setup/teardown, profile/init/exit hooks, mailbox posting/polling, GID/MAC programming, MTPT/CQC/SRQC/QPC formatting/querying, HEM install/clear hooks, QP modification, MR deregistration assist, EQ setup/cleanup, counters, and DSCP lookup.
- HNAE3 client ops `hns_roce_hw_v2_ops` implement instance init/uninit, link-state notification, and reset notification. `hns_roce_hw_v2_client` registers these with the HNAE3 bus client framework.
- WQE helpers format `struct hns_roce_v2_rc_send_wqe`, `struct hns_roce_v2_ud_send_wqe`, `struct hns_roce_v2_wqe_data_seg`, `struct hns_roce_wqe_atomic_seg`, and `struct hns_roce_wqe_frmr_seg`.
- Command queue code operates on `struct hns_roce_cmq_desc`, `struct hns_roce_v2_cmq_ring`, and `struct hns_roce_v2_priv`.
- Context programming uses mailbox buffers containing v2 context structs from the header: QPC, CQC, SRQC, MPT, EQC, SCCC, SGID/SMAC/GMV tables, and CMQ request payloads.
- Private v2 state lives in `struct hns_roce_v2_priv`: HNAE3 handle, command queue, extended link table, and HIP08 reserved free-MR resources.
- DIP congestion-control sharing uses `struct hns_roce_dip` entries in `hr_dev->qp_table.dip_xa`.

## Control Flow

Module load calls `hns_roce_hw_v2_init()`, initializes debugfs, and registers `hns_roce_hw_v2_client` with HNAE3. When HNAE3 probes a matching PCI function, `hns_roce_hw_v2_init_instance()` validates reset state and PCI ID, allocates `struct hns_roce_dev`, allocates v2 private state, fills device configuration from the HNAE3 handle in `hns_roce_hw_v2_get_cfg()`, then calls generic `hns_roce_init()`. Uninit and reset paths reverse this through `hns_roce_exit()`, freeing private memory and the IB device.

Profile setup starts with CMQ initialization, queries hardware and firmware versions, then takes PF or VF paths. PF setup queries function info, configures global RoCE parameters, sets VF switch behavior, queries capability descriptors, queries PF resources and timer resources, applies software defaults, allocates per-function HEM resources, configures BA table attributes, and configures QPC/SCCC entry sizes on HIP09+. VF setup queries caps/resources, applies defaults, and configures BA table attributes. `apply_func_caps()` normalizes firmware data into `hr_dev->caps`, including hop counts, page-size caps, reserved counts, vector depths, GID table length, and revision-specific defaults.

Send posting runs under `qp->sq.lock` in `hns_roce_v2_post_send()`. It rejects invalid QP/device states, checks WQ overflow and SGE limits, obtains the SQ WQE slot, computes the owner bit, formats RC or UD WQEs, traces the WQE, advances SQ head and extended-SGE index, then uses either DirectWQE (`write_dwqe()`) for a single direct-capable request or a normal SQ doorbell (`update_sq_db()`). RC formatting maps IB opcodes to hardware opcodes, fills RDMA/atomic/FRMR/send-with-invalidate fields, handles inline data placement, and spills extra SGEs into the extended-SGE area. UD formatting fills address-vector, QKey, remote QPN, message length, and extended SGEs.

Receive posting runs under `hr_qp->rq.lock` in `hns_roce_v2_post_recv()`. It checks reset/QP state, overflow, and SGE count, fills receive WQE SGEs, records WR IDs, advances RQ head, and updates either record doorbell memory or MMIO doorbell. SRQ receive posting follows the same broad shape, but allocates an SRQ WQE index from a bitmap, writes the index queue, stores WR ID by WQE index, and rings the SRQ doorbell.

CQ polling obtains owned CQEs via the CQE owner bit, looks up the current QP from CQE QPN, advances SQ/RQ/SRQ tails, maps hardware CQE opcodes/status to `ib_wc`, frees SRQ WQE indices where needed, flushes error QPs for most non-success/non-flush statuses, and updates the CQ consumer doorbell. If the device is fully uninitialized, polling switches to software completions for outstanding WQ entries.

QP modification builds a context and a mask buffer, where cleared mask bits select fields to update. `hns_roce_v2_set_abs_fields()` handles allowed state transitions and the major state-specific setup: RESET->INIT static QP fields, INIT->RTR RQ/TRRL/IRRL/path/congestion setup, and RTR->RTS SQ buffer and retry fields. `hns_roce_v2_set_opt_fields()` applies AV, timeout, retry, PSN, RDMA atomic/read limits, access flags, RNR timer, and QKey updates. The context/mask pair is sent through `HNS_ROCE_CMD_MODIFY_QPC`. Destroying a QP first stops pending flush work, releases DIP sharing if used, transitions to RESET when appropriate, cleans CQEs, removes the QP from lookup tables, and delegates generic QP resource destruction.

HEM and memory context flow is split between base-address programming and context formatting. `hns_roce_v2_set_hem()` computes multi-hop table indices and writes either intermediate base tables or final HEM DMA addresses by mailbox/CMQ command. `hns_roce_v2_clear_hem()` destroys mailbox-managed context tables. MPT/MTPT helpers format MR, rereg MR, and fast-reg MR contexts. CQC/SRQC/QPC/EQC helpers format hardware context buffers before generic create/modify/query mailbox commands.

Interrupt setup allocates EQ contexts for CEQs and AEQs, creates hardware EQCs, allocates an ordered workqueue, requests abnormal/AEQ/CEQ MSI-X handlers, and enables interrupt masks. AEQ interrupt handling consumes async events, triggers QP flush or command completion inline for selected events, then queues work for generic QP/CQ/SRQ event delivery and logging. CEQ interrupt handling schedules bottom-half work that consumes completion EQEs and calls `hns_roce_cq_completion()`. Abnormal interrupts can request NIC reset on AEQ overflow or queue HIP09+ FMEA ECC recovery work.

Reset notification is coordinated with HNAE3 instance/reset states. DOWN disables doorbells and mmap access and marks the RoCE device reset-down. UNINIT tears down the current instance after a small delay. INIT attempts full reinitialization and resumes bonding. Command and doorbell paths check reset counters and HNAE3 reset status to avoid issuing commands while reset is active.

## Dependencies

- Linux kernel RDMA core: `ib_qp`, `ib_cq`, `ib_srq`, `ib_wc`, AH/GID helpers, uverbs context helpers, CQ polling modes, mmap disassociation, and standard IB QP state/attribute flags.
- HNS RoCE core headers: generic device, command, HEM, common register helpers, tracepoints, bonding support, QP/CQ/SRQ/MR allocation helpers, and core event dispatch.
- HNAE3 network client API: client registration, handle reset state, PCI vector and BAR information, AE reset operations, and netdev information.
- Kernel primitives: DMA coherent allocation, MMIO accessors, spinlocks, mutexes, xarray, bitmaps, workqueues, completions, IRQ registration, polling/timeouts, and atomic counters.
- Hardware register definitions and context bitfield definitions from `hns_roce_hw_v2.h` and shared HNS headers.

## Integration Points

- The generic HNS RoCE core calls into `hns_roce_hw_v2` through `hr_dev->hw`; this file supplies all hardware-specific behavior needed by the core.
- RDMA core calls the installed `ib_device_ops` for posting, polling, modifying, draining, and querying resources.
- HNAE3 calls `hns_roce_hw_v2_ops` for device lifecycle, link changes, and reset events.
- HNS bonding code calls exported `hns_roce_bond_init_client()`, `hns_roce_bond_uninit_client()`, and `hns_roce_cmd_bond()`.
- CMQ commands provide control-plane access for firmware-visible operations; mailbox commands provide context-table operations.
- Doorbells and record doorbells integrate WQE/CQE producer-consumer state with hardware MMIO or DMA-visible memory.
- EQ interrupt handling feeds generic CQ completions and async QP/CQ/SRQ event delivery.

## Risks

- Context masks are inverted semantics: a zero mask bit means "modify this field." Missing a `hr_reg_clear()` can silently leave hardware fields unchanged, while clearing the wrong field can corrupt QP/CQ/SRQ state.
- Owner-bit ordering is critical. WQE and CQE handling uses DMA barriers around owner bits; reordering can expose partially written WQEs or stale CQEs to hardware/software.
- Reset races are complex. CMQ, mailbox, DirectWQE, and doorbell paths all rely on `is_reset`, `dis_db`, reset counters, and HNAE3 state; missing a guard risks MMIO during reset or lost reinit rollback.
- Revision-specific behavior is pervasive. HIP08 differs in QPC size, timeout scaling, VLAN bits, free-MR workaround, congestion/SCCC behavior, and VF support restrictions; HIP09+ adds GMV/DIP/ECC paths.
- Resource sizing depends on firmware-reported caps plus derived page/hop calculations. Incorrect caps can overrun hardware tables, exceed LLM depth, or create invalid BA page-size programming.
- CQ cleanup and software completion paths mutate queue tails while coordinating with QP destruction, reset, and SRQ bitmap freeing. Lock ordering with CQ/QP locks must remain consistent.
- `hns_roce_v2_destroy_qp()` logs errors from reset transition but returns `0` after generic destruction, so callers do not observe some hardware cleanup failures.
- Several table and address writes rely on hardware-specific shifts and packed unaligned fields; endian or alignment mistakes can break interoperability without compile-time warnings.

## Test and Build Signals

- This is kernel driver code; primary build signal is a kernel build with HNS RoCE/HNAE3/RDMA options enabled. Compile coverage should catch missing symbols, wrong struct sizes, duplicate prototypes, and signature mismatches.
- Sparse/smatch-style checks are valuable for endian annotations, DMA address truncation, lock usage, and unchecked error paths.
- Runtime smoke signals include successful HNAE3 client registration, CMQ initialization, hardware/firmware capability queries, EQ creation, IRQ request, and `hns_roce_init()` completion.
- RDMA functional tests should exercise RC and UD send/receive, inline sends, extended SGEs, atomics, FRMR on HIP09+, CQ notify/poll, SRQ post/query/modify, QP state transitions, MR registration/rereg/deregistration, and reset recovery.
- Hardware-specific validation should include PF and VF profiles, HIP08 and HIP09+ devices, reset-notify sequences, link-down event dispatch, abnormal interrupt/ECC recovery, and bond init/uninit/active-port commands.
