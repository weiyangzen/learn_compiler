# Research: sources/linux/drivers/scsi/qla4xxx/ql4_iocb.c

## Purpose
`ql4_iocb.c` builds and submits request queue entries to qla4xxx firmware. It handles normal SCSI command IOCBs, marker IOCBs, passthrough iSCSI PDU IOCBs, mailbox-as-IOCB requests for ping, and chip-specific queue doorbell/completion register updates.

## Important APIs/Data Structures
Public APIs include `qla4xxx_send_marker_iocb`, `qla4_83xx_queue_iocb`, `qla4_83xx_complete_iocb`, `qla4_82xx_queue_iocb`, `qla4_82xx_complete_iocb`, `qla4xxx_queue_iocb`, `qla4xxx_complete_iocb`, `qla4xxx_send_command_to_isp`, `qla4xxx_send_passthru0`, and `qla4xxx_ping_iocb`.

Important internal helpers are `qla4xxx_space_in_req_ring()`, `qla4xxx_advance_req_ring_ptr()`, `qla4xxx_get_req_pkt()`, `qla4xxx_alloc_cont_entry()`, `qla4xxx_calc_request_entries()`, `qla4xxx_build_scsi_iocbs()`, `qla4xxx_get_new_mrb()`, and `qla4xxx_send_mbox_iocb()`. Data structures include `struct srb`, `struct scsi_cmnd`, `struct ddb_entry`, `struct command_t3_entry`, `struct continuation_t1_entry`, `struct qla4_marker_entry`, `struct passthru0`, `struct ql4_task_data`, `struct mrb`, and `struct mbox_cmd_iocb`.

## Control Flow
Normal command submission enters `qla4xxx_send_command_to_isp()`. Under `hardware_lock`, it checks `AF_ONLINE`, maps the SCSI scatterlist, calculates how many request entries are needed, checks ring space and IOCB high-water limits, fills a `command_t3_entry`, copies CDB and transfer direction flags, advances the request pointer, emits continuation entries for extra DSDs, marks the SRB active and DMA-valid, accounts IOCB usage, and rings the firmware doorbell through `ha->isp_ops->queue_iocb()`.

Marker submission reserves one queue entry, fills `ET_MARKER`, sets target, modifier, and LUN, and queues it. Passthrough submission fills `ET_PASSTHRU0`, copies iSCSI payload into the request buffer when needed, attaches input/output DSDs, sets passthrough flags, and queues it. Ping uses a mailbox IOCB: it allocates an `mrb`, reserves a request entry, picks a free `active_mrb_array` handle, copies mailbox registers into the IOCB, queues it, and completion is later handled by `ql4_isr.c`.

## Dependencies
The file depends on driver definitions, firmware IOCB structures, global prototypes, inline helpers, SCSI tagged command access, scatter-gather DMA APIs, libiscsi task/session structures, chip-specific register accessors, spinlocks, memory barriers, and `ha->isp_ops`. It also depends on `ql4_isr.c` to return completions and decrement outstanding IOCB accounting.

## Integration Points
SCSI queuecommand paths call `qla4xxx_send_command_to_isp()`. Error-handling paths call `qla4xxx_send_marker_iocb()`. iSCSI passthrough management calls `qla4xxx_send_passthru0()`. User ping events call `qla4xxx_ping_iocb()` and complete through mailbox status IOCBs in the response queue. Queue doorbell functions are selected in the adapter operations table for 40xx, 82xx, or 83xx hardware.

## Risks
Ring accounting is the main risk. `req_q_count`, `request_in`, `iocb_cnt`, and continuation entries must stay synchronized with firmware and response processing. On queueing errors after successful DMA mapping, `scsi_dma_unmap()` must run. The active MRB handle allocator does not explicitly fail if all handles are occupied; changes here should verify full-array behavior. DMA endian conversions and memory barriers are required before queue doorbells. Passthrough copies depend on task buffer lengths being valid.

## Test/Build Signals
Build signals include clean compilation against SCSI, libiscsi, and firmware IOCB structures. Runtime signals include successful SCSI I/O, correct scatter-gather transfers across command and continuation entries, no request ring overrun, correct response completions, working marker task-management flows, working iSCSI passthrough PDUs, and ping events completing through AEN/workqueue paths.
