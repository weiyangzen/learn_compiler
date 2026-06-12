# Research: sources/linux/drivers/scsi/bnx2i/bnx2i.h

## Purpose
Provides the central private interface for the bnx2i iSCSI offload driver. It declares driver constants, hardware limits, register helpers, statistics helpers, command/connection/HBA/endpoint/queue data structures, state bits, globals, and cross-file function prototypes.

## Important APIs/Data Structures
Important structures are `struct generic_pdu_resc`, `struct bd_resc_page`, `struct io_bdt`, `struct bnx2i_cmd`, `struct bnx2i_conn`, `struct iscsi_cid_queue`, `struct bnx2i_stats_info`, `struct bnx2i_hba`, `struct qp_info`, `struct ep_handles`, `struct bnx2i_endpoint`, `struct bnx2i_work`, and `struct bnx2i_percpu_s`. Important constants include queue and command limits, BD split limits, queue element sizes, context offset macros, chip-type bits, adapter-state bits, endpoint-state bits, 57710 doorbell structures, and `REG_RD`/`REG_WR` plus 32-bit/64-bit stats macros. Prototypes expose module lifecycle callbacks, CNIC callbacks, send helpers, queue allocation/free, endpoint mapping, and completion processing.

## Control Flow
This header has no executable flow, but it defines the state machines used by the implementation. `struct bnx2i_hba` tracks adapter registration, queue sizes, endpoint lists, CID queues, and adapter state. `struct bnx2i_endpoint` tracks offload, connect, update, disconnect, cleanup, TCP FIN/RST, and failure states. `struct qp_info` controls SQ/RQ/CQ producer/consumer movement. Function prototypes connect module initialization, CNIC event handling, firmware message submission, and libiscsi completion flow.

## Dependencies
Includes Linux module, PCI, locking, interrupt, scheduling, network, completion, kthread, CPU hotplug, SCSI, libiscsi, iSCSI transport, CNIC interface, bnx2x management firmware request, and local HSI/constant headers. It is used by all bnx2i implementation files.

## Integration Points
`bnx2i_init.c` owns module parameters, adapter list management, CPU hotplug threads, and CNIC registration declared here. `bnx2i_hwi.c` uses the HBA, endpoint, queue-pair, and work structures for firmware interaction and CQE processing. `bnx2i_iscsi.c` and `bnx2i_sysfs.c` provide transport/session behavior and sysfs groups referenced by extern declarations.

## Risks
This file concentrates shared ABI and concurrency assumptions. Queue sizes, context ID interpretation, and doorbell offsets differ between 570x and 57710 devices; incorrect constants can break offload. `struct bnx2i_hba` and endpoint lists are shared across CNIC callbacks, network events, error recovery, and user-driven iSCSI operations, so locking contracts in comments must be preserved. Statistics macros differ by word size and require careful use on 32-bit systems.

## Test/Build Signals
Successful builds of all bnx2i objects are the primary compile-time signal. Runtime validation should cover adapter identification, firmware init, endpoint offload state transitions, CID allocation and lookup, SQ/RQ/CQ wraparound, per-CPU work queuing, sysfs group exposure, and stats retrieval through CNIC.
