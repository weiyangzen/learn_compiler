# Research: sources/linux/drivers/scsi/qla2xxx/qla_target.c

## Purpose

`qla_target.c` implements the target-mode side of the QLogic `qla2xxx` Fibre Channel driver. It is the low-level-driver bridge between qla2xxx firmware IOCBs and the Linux target fabric module exposed through `ha->tgt.tgt_ops`. The file receives ATIO, CTIO, immediate notify, ABTS, and async-event traffic from the adapter, creates or tears down target sessions, dispatches SCSI commands and task-management requests to target core, and transmits data/status or termination IOCBs back to firmware.

The file also owns target-mode initialization and teardown: parsing target/initiator mode module parameters, allocating target-mode caches and workqueues, configuring ATIO queues and NVRAM target bits, registering lports with the external target module, and creating or removing per-host `struct qla_tgt` state.

## Important APIs and Data Structures

- Module parameters and globals: `ql2xtgt_tape_enable`, `qlini_mode`, `ql2xuctrlirq`, `ql2x_ini_mode`, `qla_sam_status`, `tc_sam_status`, `qla_tgt_wq`, `qla_tgt_mutex`, and `qla_tgt_glist`.
- Allocation pools: `qla_tgt_mgmt_cmd_cachep`, exported `qla_tgt_plogi_cachep`, and `qla_tgt_mgmt_cmd_mempool` back task-management and PLOGI ACK state.
- Core target structures used throughout: `struct qla_tgt`, `struct qla_tgt_cmd`, `struct qla_tgt_mgmt_cmd`, `struct qla_tgt_prm`, `struct qla_tgt_srr`, `struct qla_tgt_sess_op`, `struct qla_qpair_hint`, `struct fc_port`, `struct scsi_qla_host`, `struct qla_hw_data`, `struct qla_qpair`, `struct req_que`, and `struct rsp_que`.
- Firmware IOCB formats handled directly: `struct atio_from_isp`, `struct imm_ntfy_from_isp`, `struct ctio7_to_24xx`, `struct ctio7_from_24xx`, `struct ctio_crc2_to_fw`, `struct ctio_crc_from_fw`, `struct abts_recv_from_24xx`, `struct abts_resp_to_24xx`, `struct abts_resp_from_24xx_fw`, and `struct nack_to_isp`.
- Exported target operations include `qlt_unreg_sess`, `qlt_stop_phase1`, `qlt_stop_phase2`, `qlt_free_mcmd`, `qlt_xmit_tm_rsp`, `qlt_xmit_response`, `qlt_rdy_to_xfer`, `qlt_srr_abort`, `qlt_send_term_exchange`, `qlt_abort_cmd`, `qlt_free_cmd`, `qlt_lport_register`, `qlt_lport_deregister`, and `qlt_enable_vha`.
- Major callback entry points for the rest of qla2xxx include `qlt_24xx_process_atio_queue`, `qlt_response_pkt_all_vps`, `qlt_async_event`, `qlt_fc_port_added`, `qlt_vport_create`, NVRAM/ring configuration helpers, memory allocation helpers, and MSI-X ATIO interrupt handling.

## Control Flow

Target startup begins in `qlt_init`, which validates IOCB structure sizes, parses `qlini_mode`, and, when target mode is enabled, creates slab caches, a management-command mempool, and the per-CPU `qla_tgt_wq`. Probe and vport setup call `qlt_probe_one_stage1` or `qlt_vport_create` to initialize target host fields, ATIO queue addresses, unknown-ATIO work, active-mode defaults, and eventually `qlt_add_target`. `qlt_add_target` allocates `struct qla_tgt`, initializes qpair hints and the LUN-to-qpair btree, installs session and SRR work items, places the target on `qla_tgt_glist`, and notifies upper target ops when available.

The receive path starts at the ATIO queue. `qlt_24xx_process_atio_queue` walks firmware ATIO entries until it reaches `ATIO_PROCESSED`, rejects corrupted FCP command frames with a terminate exchange, routes valid entries through `qlt_24xx_atio_pkt_all_vps`, marks entries processed, issues `wmb()`, and updates the ATIO out register. `qlt_24xx_atio_pkt_all_vps` handles NPIV routing by destination ID or VP index and queues unknown destination ATIOs on `unknown_atio_list` for `qlt_unknown_atio_work_fn`.

For normal SCSI commands, `qlt_24xx_atio_pkt` checks for unknown exchange addresses, qfull thresholds, and task-management flags. Non-management commands call `qlt_handle_cmd_for_atio`, which finds the session, takes a session kref, allocates a `qla_tgt_cmd` through `tgt_ops->get_cmd`, copies the ATIO including extended CDB handling, assigns a LUN-affine qpair, places the command on `qla_cmd_list`, and queues `qlt_do_work`. `__qlt_do_work` decodes task attribute, direction, bidirectional state, and data length, then invokes `tgt_ops->handle_cmd`; failures terminate the exchange and release the command.

Target-core transmit callbacks return through `qlt_rdy_to_xfer` for write data-out and `qlt_xmit_response` for data-in/status. Both paths map scatterlists with `dma_map_sg`, reserve request entries with `qlt_check_reserve_free_req`, build CTIO7 or CRC2/DIF IOCBs, load continuation DSDs when needed, update command state, issue memory barriers, and ring firmware through `qla2x00_start_iocbs` or qpair-specific `reqq_start_iocbs`. Completion arrives in `qlt_response_pkt` and `qlt_do_ctio_completion`, which validates handles with `qlt_ctio_to_cmd`, unmaps DMA, handles CTIO error statuses, forwards successful write-data completions to `tgt_ops->handle_data`, and frees completed commands through `tgt_ops->free_cmd`.

Task management is handled from ATIO task flags, immediate notify events, LOGO/PRLO/TPRLO, and ABTS. `qlt_issue_task_mgmt` and `__qlt_24xx_handle_abts` allocate `qla_tgt_mgmt_cmd` objects, choose qpair/cpuid, optionally mark queued commands aborted, and run `qlt_do_tmr_work` on `qla_tgt_wq`. Completion from target core calls `qlt_xmit_tm_rsp`, which sends notify ACKs, task-management CTIOs, or ABTS responses and then frees the management command through upper-layer or LLD ownership rules.

Session lifecycle is centered on `fc_port` objects plus target-core session callbacks. Login handling (`qlt_handle_login`, `qlt_24xx_handle_els`, PLOGI ACK helpers) detects same-WWN and conflicting nport ID/loop ID sessions, delays PLOGI/PRLI ACKs until conflicting sessions are gone, creates new sessions via `qla24xx_post_newsess_work`/`qlt_create_sess`, and updates firmware login state. Deletion paths (`qlt_schedule_sess_for_deletion`, `qla24xx_delete_sess_fn`, `qlt_unreg_sess`, `qlt_free_session_done`) coordinate target-core shutdown/free callbacks, async LOGO/PRLO, NVMe and EDIF cleanup, pending command waits, loop ID cleanup, PLOGI ACK release, relogin scheduling, and waitqueue wakeups.

SRR and ABTS recovery are substantial side paths. Immediate notify SRR is converted into `struct qla_tgt_srr` by `qlt_prepare_srr_imm`, then paired with a CTIO `CTIO_SRR_RECEIVED` event by `qlt_prepare_srr_ctio`. `qlt_handle_srr` validates chip reset generation, command state, SRR UI type, retry offset, timeout, and protection limitations before accepting and retransmitting status/data or rejecting and terminating. ABTS handling routes through `qlt_24xx_handle_abts`, target-core task management, and `qlt_handle_abts_completion`, with retry termination logic for unresolved exchanges.

Shutdown flows use `qlt_stop_phase1` and `qlt_stop_phase2`. Phase 1 sets `tgt_stop`, schedules all sessions for deletion, flushes session work, waits for `sess_count` to drain, and may disable target mode on the VHA. Phase 2 transitions to `tgt_stopped`, updates active mode, and may request an adapter reset for exclusive initiator-mode restoration. `qlt_release` removes qpair hints, drops the target from the global list, destroys LUN btrees, and calls upper target removal hooks for vports.

## Dependencies

- Linux kernel services: module parameters, slab caches, mempools, workqueues, delayed work, waitqueues, krefs, spinlocks, mutexes, btrees, DMA mapping/coherent allocation, PCI device access, SCSI host APIs, scatterlists, unaligned access helpers, jiffies/timeouts, and interrupt handling.
- qla2xxx internal APIs and state from `qla_def.h` and `qla_target.h`: firmware queue access, IOCB allocation/start helpers, debug/logging, port discovery helpers, async SP/work helpers, DPC reset flags, qpair maps, NVRAM/init-control-block formats, EDIF/NVMe hooks, and adapter capability macros.
- Target fabric integration through `ha->tgt.tgt_ops`: session lookup/update/reference/shutdown/free, command allocation/reference/release/free, command handling, data completion handling, task-management handling, DIF tag callbacks, ACL checks, and target add/remove hooks.
- Fibre Channel and SCSI protocol constants: ELS/PLOGI/PRLI/LOGO/PRLO/TPRLO, FCP task attributes, SAM status, target protection operation modes, DIF sense codes, ABTS response status, CTIO statuses, and FC host class reporting.

## Integration Points

- Firmware ingress: `qlt_24xx_process_atio_queue`, `qla83xx_msix_atio_q`, `qlt_response_pkt_all_vps`, `qlt_handle_abts_recv`, and `qlt_async_event` are called by interrupt/response handling elsewhere in qla2xxx.
- Firmware egress: CTIO, NOTIFY_ACK, ABTS response, terminate exchange, busy/status, and NVRAM/ring configuration helpers write qla2xxx request queues and hardware registers.
- Target core: upper-layer target fabric code registers lports through `qlt_lport_register`, supplies `tgt_ops`, and calls exported transmit, abort, free, and stop APIs.
- Discovery/session management: the file cooperates with qla2xxx fcport discovery lists, remote port registration, `qla24xx_post_newsess_work`, async NACK SPs, AEN events, relogin DPC flags, and port database/GID-list mailbox commands.
- Multi-queue integration: LUN-to-qpair mapping in `lun_qpair_map`, qpair hint lists, `queue_work_on` CPU affinity, and `qlt_clr_qp_table` distribute commands and reset mapping when active qpairs change.
- Security and protocol extensions: EDIF authentication gates login/PRLI handling and counts encrypted bytes; NVMe remote ports are unregistered during session teardown; DIF/PI support uses CRC2 CTIO context allocation and target-provided tag callbacks.

## Risks

- Locking is highly sensitive. Many routines require `hardware_lock`, `sess_lock`, qpair locks, `atio_lock`, `cmd_list_lock`, or target mutexes, and comments note that some qla2xxx helpers may drop and reacquire locks. Misordering can cause deadlocks or races between IRQ, workqueue, and teardown contexts.
- Session lifetime depends on krefs, target-core callbacks, delayed PLOGI ACK references, `free_pending`, `deleted`, and multiple workqueues. Missing a `put_sess`, releasing PLOGI ACKs too early, or scheduling deletion during registration can create leaks, use-after-free, or stalled login/logout.
- Command lifetime depends on firmware handles, CTIO completion validation, DMA unmapping, SRR command refs, qfull fallback commands, and target-core release callbacks. Failure paths must keep `num_pend_cmds`, `outstanding_cmds`, `sg_mapped`, and command state consistent.
- Firmware reset generation checks are critical. Paths compare `reset_count` and `chip_reset` to avoid completing stale commands after resets; missing such checks can complete old exchanges against new firmware state.
- Request queue accounting is manual. `qlt_check_reserve_free_req`, `req->cnt`, continuation entries, and handle allocation must match actual IOCBs emitted; undercounting can corrupt firmware queues, while overcounting can starve I/O.
- SRR support is complex and conditional. It rejects protected nonzero-offset retries, times out repeated SRRs, includes firmware-version blacklisting for SLER, and mutates scatterlists for retry offsets; errors here can retransmit wrong data or leak SG allocations.
- DIF/CRC2 handling allocates DMA pool contexts, builds separate data/protection DSDs, and relies on cleanup through `qlt_unmap_sg`; any early return must leave enough state for cleanup without double-freeing contexts.
- qfull and exchange-starvation recovery intentionally drops or queues commands and can trigger firmware dumps/resets. Threshold changes can affect stability under memory pressure or heavy initiator load.
- Login handling rejects insecure EDIF states and delays ACKs around conflicting sessions. Incorrect policy or state transitions can prevent initiators from logging in, leak nport handles, or cause repeated relogin loops.

## Test and Build Signals

- Compile-time signals include `BUILD_BUG_ON` checks for CTIO IOCB structure sizes and assumptions such as `qla_tgt_sess_op` ending with `atio` for extended CDB copies.
- Kernel build coverage should compile `qla_target.c` with the qla2xxx driver and target-mode configuration enabled, including NPIV, mq/MSI-X, EDIF, NVMe, and T10 PI/DIF options when available.
- Runtime initialization signals are fatal logs from `qlt_init` cache/mempool/workqueue allocation failures, `qlt_parse_ini_mode` rejection, target capability warnings in `qlt_add_target`, and ATIO DMA allocation failures in `qlt_mem_alloc`.
- Functional signals include successful `qlt_lport_register`, `qlt_enable_vha`, target creation in `qlt_add_target`, session creation through `qlt_fc_port_added`/PLOGI/PRLI paths, SCSI command dispatch via `tgt_ops->handle_cmd`, data/status completions through `qlt_do_ctio_completion`, and clean session deletion with `sess_count` reaching zero.
- Error-path tests should cover qfull thresholds, command allocation failure, CTIO errors (`INVALID_RX_ID`, reset, aborted, timeout, port logged out, DIF error, SRR received), ABTS rejection and retry, SRR accept/reject for status/data-in/data-out, corrupted ATIO frames, unknown VP/D_ID routing, chip resets during outstanding commands, and target stop while commands/sessions are active.
- Teardown signals include `qlt_stop_phase1` draining session work and sessions, `qlt_stop_phase2` marking stopped, `qlt_remove_target` releasing qpair hints and btrees, and `qlt_exit` destroying the workqueue, mempool, and caches without pending work.
