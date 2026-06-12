# Research: sources/linux/drivers/scsi/bnx2i/bnx2i_hwi.c

## Purpose
Implements the bnx2i hardware/firmware interface. It prepares iSCSI SQ work queue elements, submits CNIC KWQEs for firmware init and connection management, allocates and maps queue-pair resources, processes CQ/KCQ completions, handles firmware TCP/iSCSI errors, runs per-CPU completion threads, and exports the CNIC ULP callback table.

## Important APIs/Data Structures
Send-side APIs include `bnx2i_send_fw_iscsi_init_msg`, `bnx2i_send_conn_ofld_req`, `bnx2i_send_conn_destroy`, `bnx2i_update_iscsi_conn`, `bnx2i_send_iscsi_login`, `bnx2i_send_iscsi_tmf`, `bnx2i_send_iscsi_text`, `bnx2i_send_iscsi_scsicmd`, `bnx2i_send_iscsi_nopout`, `bnx2i_send_iscsi_logout`, and `bnx2i_send_cmd_cleanup_req`. Resource APIs are `bnx2i_alloc_qp_resc`, `bnx2i_free_qp_resc`, `bnx2i_map_ep_dbell_regs`, `bnx2i_get_rq_buf`, `bnx2i_put_rq_buf`, and `bnx2i_arm_cq_event_coalescing`. Completion and callback pieces include `bnx2i_process_scsi_cmd_resp`, `bnx2i_percpu_io_thread`, `bnx2i_indicate_kcqe`, netevent and CM callbacks, and exported `struct cnic_ulp_ops bnx2i_cnic_cb`.

## Control Flow
Firmware initialization adjusts queue sizes, fills `iscsi_kwqe_init1/init2`, sets error masks, and submits them through CNIC. Endpoint setup allocates SQ/CQ/RQ DMA memory and page tables, initializes queue pointers/indexes, lays out PTEs differently for 570x and 57710 chips, submits connection offload KWQEs, maps doorbell registers, and arms CQ notifications. Login, text, logout, NOP-Out, TMF, SCSI command, and cleanup send helpers fill the current SQ producer entry from libiscsi task headers or prepared command state, update SQ producer state, and ring a chip-specific doorbell.

Completion flow starts with CNIC KCQ indications. Fastpath KCQEs locate the bnx2i connection by iSCSI CID, drain CQEs in sequence-number order, and rearm event coalescing. SCSI command completions are queued to a per-CPU kthread keyed by the block request CPU; slow-path completions are processed in the indication context. CQE handlers reconstruct libiscsi response headers, copy sense or generic PDU payload data from RQ/generic buffers, update statistics, complete PDUs to libiscsi, and maintain active-command counts. Error KCQEs either log warnings once per connection or call `iscsi_conn_failure` for recovery.

## Dependencies
Depends on `bnx2i.h`, local HSI structures and constants, CNIC `submit_kwqes`/callback APIs, libiscsi task lookup and PDU completion APIs, SCSI command/block request CPU helpers, PCI DMA allocation, ioremap/writel/writew, network events, Linux kthreads, per-CPU storage, spinlocks, atomics, timers, wait queues, and endian conversions.

## Integration Points
This file is registered with CNIC through `bnx2i_cnic_cb`, which supplies ULP init/exit/start/stop callbacks from `bnx2i_init.c`, KCQE indication, netevent handling, TCP connection-manager callbacks, netlink message forwarding, and stats retrieval. It consumes endpoint/session objects created by the bnx2i iSCSI transport code and HBA objects initialized by `bnx2i_init.c`. It returns completed PDUs into libiscsi and triggers libiscsi recovery on transport errors.

## Risks
Queue memory is raw DMA shared with firmware, so producer/consumer indexes, sequence numbers, page-table endian format, and doorbell ordering are critical. Completion processing can race with connection teardown; the code checks for freed CQ resources and missing endpoints but still relies on higher-level lifetime rules. Per-CPU fallback processing must avoid losing completions when CPU hotplug removes a worker. Error-mask policy determines whether firmware protocol violations are warnings or recovery-triggering errors. Active-command accounting excludes unsolicited target async messages and can underflow if CQE classification is wrong.

## Test/Build Signals
Build requires CNIC, libiscsi, SCSI, PCI, and bnx2i HSI headers. Runtime signals include firmware init success, queue-pair allocation/free without leaks, offload/update/destroy completion wakeups, doorbell mapping on 5706/5708/5709 and 57710 paths, login/text/logout/TMF/NOP/SCSI command round trips, CHECK CONDITION sense retrieval from RQ, CQ sequence wrap, event coalescing on 10G devices, TCP FIN/RST recovery, iSCSI error warning/recovery behavior, and CPU hotplug while completions are queued.
