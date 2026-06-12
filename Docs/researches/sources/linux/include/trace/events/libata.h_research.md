# Research: sources/linux/include/trace/events/libata.h

## Purpose
`libata.h` defines extensive libata tracepoints for queued command issue/completion, taskfile load/exec, BMDMA, error handling, link resets, SFF state machine, and PIO/ATAPI data transfer.

## Important APIs/data structures
- `TRACE_SYSTEM` is `libata`.
- Trace events: `ata_tf_load`, `ata_bmdma_status`, `ata_eh_link_autopsy`, `ata_eh_link_autopsy_qc`, `ata_qc_prep`, `ata_qc_issue`, `ata_qc_complete_internal`, `ata_qc_complete_failed`, `ata_qc_complete_done`, `ata_exec_command`, `ata_bmdma_setup`, `ata_bmdma_start`, `ata_bmdma_stop`, `ata_eh_about_to_do`, `ata_eh_done`, `ata_link_hardreset_begin`, `ata_slave_hardreset_begin`, `ata_link_softreset_begin`, `ata_link_hardreset_end`, `ata_slave_hardreset_end`, `ata_link_softreset_end`, `ata_link_postreset`, `ata_slave_postreset`, `ata_std_sched_eh`, `ata_port_freeze`, `ata_port_thaw`, `ata_sff_hsm_state`, `ata_sff_hsm_command_complete`, `ata_sff_port_intr`, `ata_sff_pio_transfer_data`, `atapi_pio_transfer_data`, `atapi_send_cdb`, `ata_sff_flush_pio_task`
- Event classes/templates: `ata_qc_issue_template`, `ata_qc_complete_template`, `ata_exec_command_template`, `ata_eh_action_template`, `ata_link_reset_begin_template`, `ata_link_reset_end_template`, `ata_port_eh_begin_template`, `ata_sff_hsm_template`, `ata_transfer_data_template`, `ata_sff_template`
- Event classes snapshot ATA port/device/tag, taskfile registers, command/protocol/flags, result/error masks, EH actions, link speed/classes, HSM state, and transfer lengths.

## Control flow
libata emits traces as commands are prepared/issued/completed, taskfiles are loaded/executed, DMA starts/stops, EH diagnoses and acts, links reset, and SFF/PIO state machines move data.

## Dependencies
- Direct includes: `linux/ata.h`, `linux/libata.h`, `linux/tracepoint.h`, `linux/trace_seq.h`, `trace/define_trace.h`
- Includes `linux/ata.h`, `linux/libata.h`, `linux/tracepoint.h`, and `linux/trace_seq.h` for ATA decoders and trace formatting.

## Integration points
Primary tracing surface for SATA/PATA driver and error-recovery debugging across libata host drivers.

## Risks
ATA protocol fields are dense and require decoder knowledge; tracing command paths can be high-volume and timing-sensitive.

## Test/build signals
Build validates libata tracepoint call sites; runtime signal is `events/libata/*` during disk IO, resets, or error recovery.
