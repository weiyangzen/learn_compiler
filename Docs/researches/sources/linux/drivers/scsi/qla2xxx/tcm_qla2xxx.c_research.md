# Research: sources/linux/drivers/scsi/qla2xxx/tcm_qla2xxx.c

## Purpose
This file implements the LIO target-core fabric driver for qla2xxx Fibre Channel target mode, including normal and NPIV fabrics. It bridges qla2xxx low-level target callbacks to target-core command submission, configfs lifecycle, session lookup, task management, DIF handling, and command cleanup.

## Important APIs/data structures
Key callback tables are `tcm_qla2xxx_template`, `tcm_qla2xxx_ops`, and `tcm_qla2xxx_npiv_ops`. Important functions parse and format WWNs, allocate/free commands, handle FCP commands and WRITE data completion, queue DATA_IN/status/TMR responses, manage NodeACL/session mappings, create/drop lports and TPGs, and register configfs fabrics. The file operates on `tcm_qla2xxx_lport`, `tcm_qla2xxx_tpg`, `tcm_qla2xxx_nacl`, `qla_tgt_cmd`, `qla_tgt_mgmt_cmd`, `fc_port`, `se_session`, and `se_cmd`.

## Control flow
Module init validates firmware IOCB sizes with `BUILD_BUG_ON`, registers both fabrics, and creates a reclaim-safe workqueue. Configfs creates an lport by parsing a WWPN, initializing S_ID and loop-id lookup tables, and registering with qla target code. TPG enable starts target mode through `qlt_enable_vha`; disable runs qla target stop phases. For I/O, qla target code allocates a tagged `qla_tgt_cmd`, calls `handle_cmd`, which initializes/submits a target-core command. Target-core callbacks later call `write_pending`, `queue_data_in`, `queue_status`, or `queue_tm_rsp`, each translating back to qla low-level CTIO/TMR helpers.

## Dependencies
The implementation depends on Linux module, configfs, workqueue, btree, vmalloc, hex, and unaligned helpers; SCSI host and FC transport APIs; target-core fabric APIs; and qla2xxx headers `qla_def.h`, `qla_target.h`, and `tcm_qla2xxx.h`. It calls qla low-level helpers such as `qlt_lport_register`, `qlt_rdy_to_xfer`, `qlt_xmit_response`, `qlt_abort_cmd`, and `qlt_stop_phase*`.

## Integration points
The `qla_tgt_func_tmpl` instance is installed into `ha->tgt.tgt_ops` by the lport registration callback. Session setup uses `target_setup_session()` and then installs lookups by 24-bit S_ID and 16-bit loop ID. NPIV lport creation uses FC vport creation and binds the NPIV `scsi_qla_host` back to the target lport. Configfs attributes expose TPG demo-mode, write-protect, dynamic-session, and protection settings.

## Risks
Session teardown is race-prone: lookup tables must be cleared before waiting for outstanding commands so new ATIO/TMR processing does not pick stale ACL/session state. Command cleanup crosses hardware-lock, target-core refcount, and workqueue contexts. The loop-id table allocates 65536 entries per lport. WWN parsing is strict for configfs names, and NPIV naming must exactly match physical and virtual WWN expectations. The NPIV ops table maps demo write-protect to `tcm_qla2xxx_check_demo_mode`, which is worth auditing when changing access behavior.

## Test/build signals
Strong build signals are all `BUILD_BUG_ON` IOCB size checks passing and module registration succeeding. Runtime signals include creating/dropping `qla2xxx` and `qla2xxx_npiv` configfs fabrics, enabling/disabling TPGs, initiator login with explicit and demo ACLs, successful READ/WRITE I/O, TMR response mapping, abort cleanup, NPIV vport lifecycle, and no stale-session warnings during logout or loop-id/S_ID updates.
