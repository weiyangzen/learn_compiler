# Research: sources/linux/drivers/scsi/qla2xxx/qla_target.h

## Purpose
This header defines the qla2xxx Fibre Channel target-mode interface shared between the low-level qla2xxx driver and the TCM fabric module. It captures target IOCB formats, Fibre Channel frame helpers, target command/session state, and the callback contract used by `qla_target.c` to call into `tcm_qla2xxx.c`.

## Important APIs/data structures
The file defines target-mode constants for initiator mode selection, CTIO handles, SG segment limits, immediate notify reasons, task-management codes, and command states. Important wire/firmware structures include `nack_to_isp`, `ctio_to_2xxx`, `fcp_hdr`, `fcp_hdr_le`, `atio_from_isp`, `ctio7_to_24xx`, `ctio7_from_24xx`, CRC/DIF CTIO entries, and ABTS receive/response IOCBs. Higher-level driver structures include `qla_tgt_func_tmpl`, `qla_tgt`, `qla_tgt_cmd`, `qla_tgt_mgmt_cmd`, `qla_tgt_prm`, and `qla_tgt_srr`.

## Control flow
The header itself has only inline helpers, but it encodes the control path. Firmware ATIO and immediate-notify entries are parsed into `qla_tgt_cmd` or `qla_tgt_mgmt_cmd`; qla target code then calls callbacks in `qla_tgt_func_tmpl` for command submission, data completion, TMR handling, session lookup, DIF options, and cleanup. CTIO and ABTS response structures are filled by target transmit paths and later matched through marked completion handles.

## Dependencies
It depends on qla2xxx core definitions from `qla_def.h`, DSD formats from `qla_dsd.h`, target-core types from `<target/target_core_base.h>`, Linux list/work/spinlock primitives, endian helpers, and SCSI/FCP constants. Several declared functions are implemented by the qla2xxx target low-level code, while the callback table is implemented by `tcm_qla2xxx.c`.

## Integration points
`tcm_qla2xxx.c` includes this header and fills `qla_tgt_func_tmpl`. qla2xxx queue, ISR, reset, NVRAM, and vport paths use the exported `qlt_*` prototypes for target-mode setup, ATIO processing, CTIO transmit, TMR response, session teardown, and target memory allocation. The `QLA_TGT_MODE_ENABLED()` macro is also used by firmware dump logic to include ATIO queues when target mode is enabled.

## Risks
Most structures are firmware ABI layouts, so packing, field order, endian conversion, and expected 64-byte IOCB sizes are high risk. Completion-handle bit masks must stay outside normal initiator command handle ranges. Session and command structures carry concurrency-sensitive state touched by IRQ, workqueue, and target-core paths. Incorrect DIF, ABTS, or SRR flag handling can leak exchanges or report wrong data-integrity status.

## Test/build signals
Build signals include successful compilation of qla2xxx target support and the `BUILD_BUG_ON` size checks in `tcm_qla2xxx.c`. Runtime signals include successful target-mode login, ATIO processing, CTIO completions, TMR responses, ABTS handling, SRR recovery, and no warnings from corrupted ATIO or command-free paths.
