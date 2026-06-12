# Research: sources/linux/drivers/scsi/lpfc/lpfc_sli.h

## Purpose
`lpfc_sli.h` defines the shared Service Level Interface (SLI) request, completion, mailbox, ring, and I/O buffer structures used by the Emulex/Broadcom `lpfc` Fibre Channel driver. It is not an implementation file; it provides the in-memory contracts used by SLI-3 IOCB paths, SLI-4 WQE/CQE paths, mailbox control paths, and SCSI/NVMe I/O buffer management.

## Important APIs/Data Structures
The central command wrapper is `struct lpfc_iocbq`, which links commands on driver queues, carries SLI-3 `IOCB_t`, SLI-4 `union lpfc_wqe128`, completion state, timeout state, node/vport context, VMID tagging, and callback hooks such as `cmd_cmpl`, `fabric_cmd_cmpl`, and `wait_cmd_cmpl`. `cmd_flag` values mark ownership and behavior, including FCP/NVMe/NVMET I/O, fabric scheduling, DIF handling, VMID tagging, abort state, and outstanding completion queue state.

`LPFC_MBOXQ_t` wraps mailbox commands and SLI-4 MQEs. It stores mailbox payloads, virtual port and node context, external buffers, SGE arrays, completion callbacks, and special saved contexts for RDP, beacon/LCB, BSG, deferred PLOGI, and synchronous waits.

Queueing state is represented by `struct lpfc_sli_ring`, `struct lpfc_sli3_ring`, `struct lpfc_sli4_ring`, and `struct lpfc_sli`. These structures hold transmit queues, completion queues, post-buffer queues, unsolicited receive masks, ring statistics, mailbox queues, active mailbox pointers, mailbox timeout timer, and IOCB lookup tables.

`struct lpfc_io_buf` is the per-I/O data carrier for SCSI and NVMe operations. It holds DMA addresses, SGL pointers, the embedded `cur_iocbq`, hardware queue association, node context, status/result fields, DIF/debug state, and protocol-specific members for `struct scsi_cmnd` or `struct nvmefc_fcp_req`.

## Control Flow
The header encodes queue-oriented flow rather than executing it. Commands are allocated as `lpfc_iocbq`, linked onto `txq`, moved to `txcmplq` while outstanding, and completed through callbacks after a WCQE/IOCB response is associated with the original IOTAG/XRI. Mailbox commands follow `mboxq` to `mbox_active` to `mboxq_cmpl`, with `mbox_tmo` guarding active operations. SLI-3 rings use command/response indexes, while SLI-4 rings point at work queues and rely on CQ event wrappers.

## Dependencies
This header depends on core kernel list, wait queue, timer, spinlock, and DMA types plus lpfc hardware definitions supplied by included peers such as `lpfc_hw.h`, `lpfc_hw4.h`, and `lpfc_sli4.h` in implementation files. It references SCSI, NVMe-FC, BSG, mailbox, RDP/LCB, node, HBA, and vport types through forward declarations or includes elsewhere.

## Integration Points
The structures are consumed by lpfc SCSI submission, NVMe submission, ELS/CT handling, mailbox issue/completion, interrupt completion, abort, debugfs, VMID, and vport teardown code. `lpfc_vmid.c` uses the VMID tag fields, `lpfc_vport.c` uses mailbox context and VPI-related SLI state indirectly, and SLI-4 queue code uses the shared CQ event and I/O buffer contracts.

## Risks
The biggest risks are lifecycle and concurrency bugs: an `lpfc_iocbq` can be on several lists, has multiple callback paths, and carries timeout/abort flags that must remain synchronized with completion handling. The IOCB lookup table and IOTAG/XRI reuse make stale completions dangerous. Mailbox cleanup is also sensitive because some timeout cases deliberately defer resource release to completion handlers. `lpfc_io_buf` mixes SCSI and NVMe union fields, so callers must honor protocol-specific ownership.

## Test/Build Signals
Build coverage comes from compiling the `lpfc` driver with SCSI, NVMe-FC, and optional `CONFIG_SCSI_LPFC_DEBUG_FS` paths. Useful runtime signals include successful mailbox issue/completion, absence of leaked tx completion entries during unload, correct abort timeout behavior, stable IOTAG lookup under load, and clean SCSI/NVMe I/O with DIF and VMID options enabled.
