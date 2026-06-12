# Research: sources/linux/include/trace/events/target.h

## Purpose
This header defines Linux SCSI target tracepoints for command sequencer start and command completion. It gives target-mode visibility into initiator, LUN, tag, opcode, data length, task attribute, control byte, completion status, and sense data.

## Important APIs/data structures
Generated APIs are `trace_target_sequencer_start()` and `trace_target_cmd_complete()`. Both take `struct se_cmd *`. The header defines symbolic helpers for SCSI opcodes, target task attributes (`TCM_SIMPLE_TAG`, `TCM_HEAD_TAG`, `TCM_ORDERED_TAG`, `TCM_ACA_TAG`), and SCSI status values. `target_cmd_complete` additionally records `scsi_status`, `sense_length`, and up to 18 bytes of sense data.

Key data comes from `cmd->orig_fe_lun`, `cmd->tag`, `cmd->t_task_cdb`, `cmd->data_length`, `cmd->sam_task_attr`, `cmd->scsi_status`, `cmd->sense_buffer`, and `cmd->se_sess->se_node_acl->initiatorname`.

## Control flow
Target core code emits `target_sequencer_start` when a command enters target command sequencing. It emits `target_cmd_complete` when the command completes and status/sense information is available. The tracepoint copies the CDB and selected sense bytes immediately.

## Dependencies
The header includes `<linux/tracepoint.h>`, `<linux/trace_seq.h>`, `<scsi/scsi_proto.h>`, `<scsi/scsi_tcq.h>`, and `<target/target_core_base.h>`. It depends on target core command/session structures and SCSI helper constants such as `SAM_STAT_CHECK_CONDITION` and `SPC_ADD_SENSE_LEN_OFFSET`.

## Integration points
The tracepoints integrate with LIO/target core, SCSI fabric modules, ftrace/perf/BPF, and storage debugging. Initiator name plus LUN/tag fields allow initiator-to-command correlation across target-mode request handling.

## Risks
The opcode mapping is duplicated from SCSI trace helpers and can diverge. The initiator string dereference assumes session/node ACL fields are valid. Sense length is bounded to 18 bytes but derived from the sense buffer for check-condition status, so command completion state must be initialized.

## Test/build signals
Build signals include successful compilation with target core and SCSI constants visible. Runtime signals include start/complete pairs with matching tag/LUN/initiator, decoded opcode/task attribute/status strings, and sense bytes on check-condition completions.
