# Research: sources/linux/drivers/scsi/qla4xxx/ql4_isr.c

## Purpose
`ql4_isr.c` handles qla4xxx interrupts, response queue completions, mailbox completions, asynchronous firmware events, passthrough completions, and IRQ allocation/freeing. It translates firmware completion records into Linux SCSI and iSCSI outcomes and schedules reset or DPC work when firmware reports error states.

## Important APIs/Data Structures
Public APIs include `qla4xxx_process_response_queue`, `qla4_83xx_interrupt_service_routine`, `qla4_82xx_interrupt_service_routine`, `qla4xxx_interrupt_service_routine`, `qla4xxx_intr_handler`, `qla4_82xx_intr_handler`, `qla4_83xx_intr_handler`, `qla4_8xxx_msi_handler`, `qla4_8xxx_default_intr_handler`, `qla4_8xxx_msix_rsp_q`, `qla4xxx_process_aen`, `qla4xxx_request_irqs`, and `qla4xxx_free_irqs`.

Important internal helpers include `qla4xxx_copy_sense()`, `qla4xxx_status_cont_entry()`, `qla4xxx_status_entry()`, `qla4xxx_passthru_status_entry()`, `qla4xxx_del_mrb_from_active_array()`, `qla4xxx_mbox_status_entry()`, `qla4xxx_update_ipaddr_state()`, `qla4xxx_default_router_changed()`, and `qla4xxx_isr_decode_mailbox()`. Key structures include `struct status_entry`, `struct status_cont_entry`, `struct passthru_status`, `struct mbox_status_iocb`, `struct response`, `struct srb`, `struct mrb`, `struct aen`, and `struct scsi_qla_host`.

## Control Flow
Response processing loops while the response entry signature is not `RESPONSE_PROCESSED`. It advances the response pointer first, dispatches by entry type, marks each entry processed, and finally calls `ha->isp_ops->complete_iocb()` to update the firmware consumer index. `ET_STATUS` completes SCSI SRBs, maps firmware completion status to `cmd->result`, copies sense data, and defers completion if a status-continuation entry is expected. `ET_PASSTHRU_STATUS` finds the matching iSCSI task and queues task work. `ET_MBOX_STATUS` completes asynchronous mailbox IOCBs such as ping.

Mailbox interrupt decoding handles ordinary mailbox completions by copying mailbox registers into `ha->mbox_status`, setting `AF_MBOX_COMMAND_DONE`, and completing `mbx_intr_comp` when in interrupt-driven mode. AEN decoding logs events, updates link and IP state, queues database-changed events, posts user AEN work, schedules resets for fatal or transfer errors, records IDC notifications, and wakes DPC work when needed.

Top-level interrupt handlers differ by chip and IRQ mode. Legacy 40xx reads `ctrl_status`; 82xx validates legacy interrupt state and reads `host_status`; 83xx validates legacy interrupt pointer/function bits and calls the 83xx service routine; MSI/MSI-X paths route mailbox and response queue vectors separately where supported.

## Dependencies
The file depends on firmware constants and queue formats, global prototypes, inline DDB lookup and interrupt helpers, SCSI result codes, libiscsi session/task APIs, PCI IRQ vector APIs, workqueues, completions, spinlocks, DPC flags, and chip-specific register helpers. It depends on `ql4_iocb.c` for request-side accounting and on `ql4_init.c`/other DPC code for reset, link-change, and DDB-change follow-up.

## Integration Points
Hardware IRQ registration enters through `qla4xxx_request_irqs()` and tears down through `qla4xxx_free_irqs()`. The SCSI I/O completion path integrates with `qla4xxx_del_from_active_array()` and `qla4xxx_srb_compl()`. AEN processing integrates with DPC via `DPC_AEN`, `DPC_LINK_CHANGED`, `DPC_RESET_HA`, `DPC_RESET_HA_FW_CONTEXT`, `DPC_POST_IDC_ACK`, and `DPC_RESTORE_ACB`. Database-changed AENs call `qla4xxx_process_ddb_changed()` from `ql4_init.c`.

## Risks
Interrupt handlers run under `hardware_lock`, so long or sleeping operations must remain outside locked interrupt context. Response queue pointer advancement before processing means error exits must still complete IOCBs and schedule reset. Sense continuation depends on `ha->status_srb` being valid until all sense data is copied. AEN queue overflow drops database-change events. Reset scheduling differs for 40xx versus 80xx firmware-context recovery, and a wrong choice can be either too disruptive or insufficient. IRQ allocation has multiple fallback paths where vector indices and handler choices must match chip capabilities.

## Test/Build Signals
Build signals include clean compilation with current PCI IRQ APIs and SCSI/libiscsi types. Runtime signals include valid interrupt counts, no response queue stalls, correct SCSI result translation for success, check condition, underrun, overrun, timeout, queue full, and device-unavailable statuses, working link up/down events, DHCP/IP state updates, database-changed AEN processing, ping completion events, and correct MSI/MSI-X/INTx fallback behavior.
