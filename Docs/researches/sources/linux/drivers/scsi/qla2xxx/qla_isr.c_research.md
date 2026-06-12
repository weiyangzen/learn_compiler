# Research: sources/linux/drivers/scsi/qla2xxx/qla_isr.c

## Purpose

`qla_isr.c` is the interrupt, asynchronous-event, and completion-dispatch core for the QLogic/Broadcom `qla2xxx` Fibre Channel HBA driver. It translates hardware interrupt status, mailbox events, and response queue IOCBs into Linux SCSI, NVMe-FC, FC transport, BSG, and target-mode completions. It covers legacy ISP2100/2200 and ISP23xx interrupt flows, FWI2-capable 24xx+ response queues, MSI/MSI-X setup and teardown, Purex unsolicited ELS handling, FPIN/RDP/authentication payload staging, and recovery scheduling when firmware, PCI, or fabric events indicate trouble.

The file sits on the hot path between HBA firmware and upper layers. It owns low-level register acknowledgement, response ring advancement, mailbox completion collection, SRB handle lookup, SCSI status interpretation, and deferred work flagging for events that cannot be fully handled in interrupt context.

## Important APIs and Data Structures

- Interrupt entry points:
  - `qla2100_intr_handler()`, `qla2300_intr_handler()`, and `qla24xx_intr_handler()` handle INTx/MSI-style interrupts for older and newer chips.
  - `qla24xx_msix_default()`, `qla24xx_msix_rsp_q()`, and `qla2xxx_msix_rsp_q()` handle MSI-X default, response queue, and multi-queue qpair interrupts.
  - `qla2x00_request_irqs()`, `qla2x00_free_irqs()`, and `qla25xx_request_irq()` manage IRQ vector allocation, request/free operations, and qpair interrupt binding.

- Response queue processing:
  - `qla2x00_process_response_queue()` handles older response rings by checking `RESPONSE_PROCESSED`, dispatching response entries, and writing the response queue out pointer.
  - `qla24xx_process_response_queue()` handles FWI2 response rings using shadow or register queue input pointers, dispatching many IOCB types and deferring multi-IOCB payloads until all continuation IOCBs arrive.
  - `qla2x00_process_response_entry()` dispatches legacy response IOCBs such as status, status continuation, mailbox IOCB, and CT IOCB.

- Completion and SRB helpers:
  - `qla2x00_process_completed_request()` completes fast-posted SCSI requests by outstanding handle.
  - `qla_get_sp_from_handle()` validates queue handle/index consistency and releases firmware resources.
  - `qla2x00_get_sp_from_handle()` wraps handle lookup and clears the outstanding slot.
  - `qla2x00_status_entry()` is the primary SCSI/NVMe status decoder for normal status IOCBs.
  - `qla2x00_status_cont_entry()` continues sense-data copy across status continuation IOCBs.
  - `qla2x00_error_entry()` converts IOCB entry-status failures into host completion or fatal recovery decisions.

- Mailbox and asynchronous event APIs:
  - `qla2x00_mbx_completion()` and `qla24xx_mbx_completion()` read mailbox completion registers into `ha->mailbox_out` and set `ha->flags.mbox_int`.
  - `qla2x00_async_event()` is the central AEN switch for loop events, system errors, RSCNs, IDC events, DCBX, D-Port diagnostics, congestion notices, SFP temperature alerts, and fast-post completions.
  - `qla2x00_get_link_speed_str()`, `qla81xx_idc_event()`, `qla83xx_handle_8200_aen()`, and `qla27xx_handle_8200_aen()` provide event-specific decoding.

- Unsolicited ELS/Purex structures and APIs:
  - `struct purex_item` packages unsolicited payloads for deferred processing.
  - `qla24xx_alloc_purex_item()`, `qla24xx_copy_std_pkt()`, `qla27xx_copy_fpin_pkt()`, `qla27xx_copy_multiple_pkt()`, `__qla_copy_purex_to_buffer()`, and `__qla_consume_iocb()` manage single and continuation IOCB payload extraction.
  - `qla24xx_queue_purex_item()` links Purex work on `vha->purex_list` and sets `PROCESS_PUREX_IOCB`.
  - `qla27xx_process_purex_fpin()` passes received FPIN payloads to the FC transport through `fc_host_fpin_rcv()`.
  - `qla24xx_process_abts()` responds to received ABTS in initiator mode by issuing ELS/ABTS response IOCBs.

- Core data structures referenced throughout:
  - `struct scsi_qla_host` (`vha`) carries virtual host state, loop/vport state, deferred work flags, FC port lists, Purex queue, and counters.
  - `struct qla_hw_data` (`ha`) carries PCI device, register base, hardware flags, queue maps, MSI-X entries, mailbox state, and chip operation callbacks.
  - `struct rsp_que`, `struct req_que`, and `struct qla_qpair` model response rings, request outstanding slots, and multi-queue CPU/qpair mappings.
  - `srb_t` and `struct srb_iocb` represent in-flight commands and command-specific completion storage.
  - IOCB structures include `sts_entry_t`, `struct sts_entry_24xx`, `sts_cont_entry_t`, `struct mbx_entry`, `struct mbx_24xx_entry`, `struct logio_entry_24xx`, `struct els_sts_entry_24xx`, `struct abort_entry_24xx`, `struct vp_ctrl_entry_24xx`, `struct purex_entry_24xx`, and NVMe LS4/unsolicited structures.

## Control Flow

The interrupt path starts with an IRQ handler chosen by chip generation and interrupt mode. Legacy handlers read host status or HCCR/ISTATUS registers under `ha->hardware_lock`, check for PCI disconnect or RISC pause, then branch to mailbox completion, async event handling, or response queue processing. The 24xx+ handler uses `reg->host_status` codes such as mailbox completion, async event, response queue update, ATIO queue update, and combined ATIO/response update. In all cases the handler clears the RISC interrupt, completes mailbox waiters through `qla2x00_handle_mbx_completion()`, and schedules target ATIO processing outside the hardware lock if needed.

Response queue walking is ring based. The driver checks whether entries are available by comparing ring signatures or ring indexes, pre-advances `rsp->ring_index`/`rsp->ring_ptr`, dispatches by `entry_type`, marks each consumed entry `RESPONSE_PROCESSED`, uses `wmb()` so firmware observes the signature update, and finally writes the queue out pointer. For multi-IOCB Purex/authentication/PURLS paths, `qla_chk_cont_iocb_avail()` can roll `ring_ptr` and `ring_index` back to the current packet and return early so the next interrupt reprocesses a complete payload.

Normal SCSI status flow runs through `qla2x00_status_entry()`. The function decodes queue and handle from the IOCB, validates `ha->req_q_map` and `req->outstanding_cmds`, releases firmware resources, routes NVMe, bidirectional, and task-management completions to specialized handlers, and fast-completes `CS_COMPLETE` with zero SCSI status. For non-fast-path completions it maps firmware completion status plus SCSI status into Linux host status, handles residuals and underflow/overrun, copies sense data directly or via continuation entries, schedules session deletion on transport-disruptive statuses, handles DIF errors, and completes the SRB.

Asynchronous event control flow is a large mailbox-code switch in `qla2x00_async_event()`. It first converts several completion AEN forms into fast-post handle completions, then processes link, loop, RSCN, system error, request/response transfer error, DCBX/IDC, D-Port, temperature, transceiver, and congestion events. Many cases only set bits in `vha->dpc_flags` or post AEN work because link recovery, firmware reset, and FC discovery must happen in driver thread context rather than inside the interrupt handler.

MSI-X setup starts in `qla2x00_request_irqs()`, which tries MSI-X when supported and not disabled, falls back to MSI, then falls back to shared INTx except where unsupported. `qla24xx_enable_msix()` allocates vectors, adjusts queue counts if fewer vectors are granted, registers base/default/ATIO handlers, and enables multi-queue support when available. Per-qpair IRQ setup uses `qla25xx_request_irq()` to bind the qpair work handler and initialize CPU mapping.

## Dependencies

This file depends primarily on driver-local definitions from `qla_def.h`, target-mode callbacks from `qla_target.h`, and exported driver helpers from `qla_gbl.h`. It calls into many qla2xxx subsystems: mailbox command completion, IOCB issuing, firmware dump callbacks, DPC wakeups, FC discovery/RSCN handling, vport handling, target-mode ATIO/CTIO handling, EDIF/security helpers, NVMe-FC helpers, qpair CPU mapping, and queue resource accounting.

Kernel dependencies include PCI IRQ/vector APIs, MMIO register access helpers, spinlocks, atomics, completions, workqueues, DMA-coherent allocation, SCSI command/sense/status helpers, FC transport events and BSG replies, NVMe-FC request structures, T10 PI/DIF metadata, endian conversion helpers, and memory barriers. The file assumes interrupt-context constraints for most paths, so allocations use `GFP_ATOMIC` where needed and slow recovery is handed to deferred work bits.

Hardware dependencies are encoded through capability macros such as `IS_FWI2_CAPABLE()`, `IS_P3P_TYPE()`, `IS_QLA83XX()`, `IS_QLA27XX()`, `IS_QLA28XX()`, `IS_ATIO_MSIX_CAPABLE()`, and related chip-generation predicates. Register layouts differ between `device_reg_2xxx`, `device_reg_24xx`, and `device_reg_82xx`, and mailbox/event interpretation varies by adapter family.

## Integration Points

- Linux SCSI midlayer: SCSI commands are completed through `sp->done()`, with `DID_OK`, `DID_ERROR`, `DID_TRANSPORT_DISRUPTED`, `DID_BUS_BUSY`, `DID_RESET`, and SCSI status bits selected from firmware status. Sense data is copied into `scsi_cmnd::sense_buffer`, residuals are set with `scsi_set_resid()`, and DIF failures synthesize sense data with `scsi_build_sense()`.

- FC transport and discovery: Link up/down, LIP, LIP reset, RSCN, and port database events update loop/vport state, mark devices lost, post FC host events, schedule local loop updates, and alert virtual ports. FPIN payloads are passed to `fc_host_fpin_rcv()`.

- Target mode: Target ATIO, ABTS, CTIO, notify-ack, and all-vport response paths are integrated through `qlt_*` helpers. Some ABTS cases are handled locally for initiator mode, while target-mode capable adapters pass entries to target response/ATIO processing.

- NVMe-FC: NVMe command completions are decoded in `qla24xx_nvme_iocb_entry()`, with response IU handling, transferred-length validation, AEN counter updates, reset flags, and transport return codes. NVMe LS4 and unsolicited PURLS IOCBs are also dispatched from the 24xx response queue path.

- BSG and management: CT, ELS, bidirectional, and vendor BSG completions fill `struct fc_bsg_reply`, reply payload lengths, and vendor status values before completing the SRB.

- Firmware recovery: System errors, RISC pause, transfer errors, invalid handles, exchange starvation, IDC heartbeat failures, and PCI disconnects trigger firmware dumps, MPI dumps, chip reset work, ISP abort bits, FCoE context reset bits, or EEH work scheduling.

- IRQ and queue infrastructure: The file bridges PCI IRQ vectors to `rsp_que` or `qla_qpair` handlers and updates firmware-visible ring out pointers after response processing.

## Risks

- Ring pointer correctness is critical. `qla24xx_process_response_queue()` pre-advances the ring before dispatch and must correctly roll back for incomplete continuation IOCBs. A missed rollback or missing `RESPONSE_PROCESSED` update can drop IOCBs, livelock queue processing, or make firmware reuse entries prematurely.

- Handle validation failures often schedule broad recovery. Incorrect queue ID extraction, stale outstanding slots, or handle mismatch can escalate to ISP abort or FCoE context reset. This is appropriate for corrupted completions but risky if a benign race is misclassified.

- Interrupt context limits are tight. Several paths allocate, copy variable payloads, read MMIO registers, and call into subsystems while holding `ha->hardware_lock`. Any change that sleeps, expands lock hold time, or invokes callbacks with unexpected locking can create deadlocks or latency spikes.

- Multi-chip branching is dense. Many behaviors depend on chip-family macros and register layouts. A change that fixes one adapter generation can break mailbox decoding, interrupt clearing, or MSI-X setup for another generation.

- Sense and continuation handling spans multiple IOCBs. `rsp->status_srb` holds state between entries; mishandling early completion, missing continuation entries, or command timeout races can complete the same SRB twice or lose sense data.

- Endian and byte-swap handling is subtle. FCP payloads, status data, DIF metadata, FPIN/PURLS payloads, and NVMe ERSP data use different endian expectations. Incorrect use of `host_to_fcp_swap()`, `be32_to_cpu_array()`, or `swab32()` can silently corrupt protocol payloads.

- Recovery side effects are broad. AEN processing changes loop state, vport state, FC port deletion, management server login state, and deferred work flags. Ordering changes can alter discovery behavior after link events or RSCNs.

- MSI-X vector allocation adjusts queue capacities. Partial vector allocation recalculates max request/response queues and qpairs; off-by-one errors with ATIO vectors or base vectors can expose invalid qpair mappings or unregistered interrupt handlers.

## Test and Build Signals

- Build signal: `sources/linux/drivers/scsi/qla2xxx/Makefile` includes `qla_isr.o` in `qla2xxx-y`, so this file is part of the `qla2xxx` module built when `CONFIG_SCSI_QLA_FC` is enabled.

- Compile coverage should include multiple configuration combinations: initiator-only, target-mode capable (`CONFIG_TCM_QLA2XXX` users), NVMe-FC enabled paths, DIF/T10 PI support, MSI-X/multi-queue support, and older non-FWI2 adapters where possible.

- Runtime validation signals include successful IRQ registration/fallback logs for MSI-X, MSI, and INTx; response queue progress without stuck `RESPONSE_PROCESSED` signatures; stable command completion counters; no repeated invalid-handle warnings; and correct mailbox command wakeups.

- Link and fabric event testing should exercise loop up/down, LIP, RSCN, port logout/update, DCBX/IDC events, transceiver insertion/removal, congestion notifications, FPIN receipt, and D-Port diagnostics. Expected signals are correct `dpc_flags`, FC host events, vport state changes, and absence of unintended adapter aborts.

- I/O completion testing should cover successful SCSI commands, check-condition sense with continuation IOCBs, underflow/overrun, queue full/busy retry-delay handling, port logged-out/reset/unavailable transport statuses, DIF guard/ref/app tag errors, NVMe-FC completions with and without ERSP, bidirectional BSG completions, ELS/CT pass-through, login/logout IOCBs, abort IOCBs, and marker IOCBs.

- Stress signals are especially important because this file is interrupt-hot. Useful tests include high queue-depth SCSI I/O, multi-qpair NVMe-FC I/O, CPU affinity changes, interrupt fallback paths, firmware reset injection, PCI error/disconnect simulation, target-mode ABTS/ATIO traffic, and multi-IOCB unsolicited payloads arriving at ring wrap boundaries.
