# Research: sources/linux/drivers/scsi/bnx2fc/bnx2fc_hwi.c

## Purpose
`bnx2fc_hwi.c` implements the low-level hardware/firmware interface for the 57712-style FCoE offload path. It builds firmware KWQEs, handles KCQ/CQ completions, posts SQ entries and doorbells, initializes firmware task contexts for SCSI, ELS, ABTS, cleanup, and sequence cleanup, and allocates DMA resources required by firmware.

## Important APIs/Data Structures
Important firmware request functions:

- `bnx2fc_send_fw_fcoe_init_msg()`, `bnx2fc_send_fw_fcoe_destroy_msg()`, and `bnx2fc_send_stat_req()`.
- `bnx2fc_send_session_ofld_req()`, `bnx2fc_send_session_enable_req()`, `bnx2fc_send_session_disable_req()`, and `bnx2fc_send_session_destroy_req()`.

Important completion and queue functions:

- `bnx2fc_indicate_kcqe()`: dispatches firmware KCQEs by opcode.
- `bnx2fc_process_new_cqes()`, `bnx2fc_process_cq_compl()`, `bnx2fc_process_l2_frame_compl()`, and unsolicited completion helpers.
- `bnx2fc_add_2_sq()`, `bnx2fc_ring_doorbell()`, `bnx2fc_arm_cq()`, `bnx2fc_map_doorbell()`, `bnx2fc_get_next_rqe()`, and `bnx2fc_return_rqe()`.

Important task/resource functions:

- `bnx2fc_init_task()`, `bnx2fc_init_mp_task()`, `bnx2fc_init_cleanup_task()`, and `bnx2fc_init_seq_cleanup_task()`.
- `bnx2fc_setup_task_ctx()`, `bnx2fc_free_task_ctx()`, `bnx2fc_setup_fw_resc()`, and `bnx2fc_free_fw_resc()`.

The file uses HSI data structures from `57xx_hsi_bnx2fc.h`: KWQEs, KCQEs, SQ/CQ/RQ/XFERQ/CONFQ elements, task context entries, connection database, hash tables, statistics, and doorbells.

## Control Flow
Firmware initialization fills three init KWQEs with task table, queue sizing, dummy buffer, HSI version, hash tables, error masks, and performance configuration, then submits them through `hba->cnic->submit_kwqes()`. Session offload sends four connection-offload KWQEs with queue DMA addresses, MACs, FC IDs, VLAN information, timeouts, and capabilities. Enable, disable, destroy, stats, and firmware destroy each build a narrower KWQE and submit through CNIC.

KCQE flow enters at `bnx2fc_indicate_kcqe()`. CQ notifications trigger `bnx2fc_process_new_cqes()` for a target; offload/enable/disable/destroy completions update target flags and wake waiters; firmware init success marks the adapter up and queries link state; destroy and stats completions wake HBA waiters.

Fast-path CQ processing walks target CQ entries using consumer index and toggle bit, decodes pending versus unsolicited completions, obtains RQ buffers when needed, and dispatches by command type to SCSI, TM, ELS, ABTS, cleanup, sequence-cleanup, or unsolicited frame handlers. Work may be deferred onto per-CPU queues. Posting flow writes an SQE with XID/toggle bit, updates producer index, performs a write memory barrier, writes the producer doorbell to the mapped context BAR, and later arms CQ/RQ doorbells.

Task initialization clears the firmware task context and fills fields based on command type, data direction, device type, context ID, FCP command IU, buffer descriptors, cached SGE optimizations, FC headers, and cleanup metadata. Resource setup allocates coherent task context pages plus a BDT, segmented hash table/PBL, T2 hash table and pointer table, dummy buffer, and stats buffer.

## Dependencies
The file depends on `bnx2fc.h` for driver state, constants, local prototypes, CNIC types, and HSI layouts. It uses PCI DMA APIs, MMIO mapping/writes, endian conversion helpers, spinlocks/atomics/wait queues/completions, per-CPU driver state declared in `bnx2fc_fcoe.c`, and SCSI/libfc command/frame structures. It calls functions implemented outside this file for SCSI/TM/ELS completion, cleanup/ABTS handling, FCP command construction, L2 frame handling, and link-state updates.

## Integration Points
Downward integration is with CNIC firmware submission/completion and PCI BAR doorbells. Upward integration is with `bnx2fc_fcoe.c` firmware lifecycle and CNIC callback registration, `bnx2fc_els.c` middle-path ELS completions, SCSI command handling in adjacent objects, and target/session lifecycle state in `struct bnx2fc_rport`. The DMA resource setup feeds the init KWQEs and must complete before firmware init.

## Risks
This file has the densest firmware ABI surface. Risks include endian mistakes in task contexts and FC/FCP headers, invalid DMA address splitting, queue producer/consumer/toggle-bit errors, missing barriers before doorbells, RQ wraparound mistakes, stale target lookup by connection ID, and races between completions, timers, CPU hotplug, and session teardown. Resource allocation paths must unwind partial DMA allocations correctly. Several fields are written as raw shifted values without masking, so out-of-range context IDs or sizes would corrupt adjacent bits.

## Test/Build Signals
Build signals are successful compilation and linking against CNIC, PCI DMA, SCSI/libfc, and local completion functions. Runtime validation includes firmware init KCQE success, session offload/enable/disable/destroy completions, doorbell mapping, CQ notification processing, SCSI read/write completion, ELS completion, unsolicited ELS delivery, statistics request completion, resource cleanup on unload, and absence of queue-toggle or DMA mapping errors under I/O stress.
