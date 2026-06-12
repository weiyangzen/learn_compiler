# Research: sources/linux/include/trace/events/scsi.h

## Purpose
This header defines SCSI mid-layer tracepoints for command dispatch, dispatch errors, command completion, command timeout, and error-handler wakeups. It gives structured visibility into SCSI command descriptor blocks, queue tags, protection information, result status, and sense data.

## Important APIs/data structures
Generated APIs include `trace_scsi_dispatch_cmd_start`, `trace_scsi_dispatch_cmd_error`, `trace_scsi_dispatch_cmd_done`, `trace_scsi_dispatch_cmd_timeout`, and `trace_scsi_eh_wakeup`. The reusable `scsi_cmd_done_timeout_template` is shared by done and timeout events. Important fields include host/channel/id/lun, opcode, command length, request tag, scheduler tag, data/protection scatterlist counts, protection operation, raw CDB bytes, result, sense key, ASC, and ASCQ.

The header defines symbolic formatting helpers for SCSI opcodes, host bytes, status bytes, protection operations, and queue return codes. It declares `scsi_trace_parse_cdb()` and wraps it with `__parse_cdb()` for human-readable CDB decoding.

## Control flow
The SCSI mid-layer emits the start event before dispatching a command, the error event when dispatch returns an MLQUEUE-style error, the done/timeout events at completion or timeout handling, and the error-handler wakeup event when a host error-handler thread is signaled. Each event snapshots command state from `struct scsi_cmnd`.

## Dependencies
The header includes `<scsi/scsi_cmnd.h>`, `<scsi/scsi_host.h>`, `<linux/tracepoint.h>`, and `<linux/trace_seq.h>`. It depends on SCSI request helpers such as `scsi_cmd_to_rq()`, `scsi_sg_count()`, `scsi_prot_sg_count()`, `scsi_get_prot_op()`, and sense normalization helpers.

## Integration points
The tracepoints are consumed by SCSI debugging, block/storage performance analysis, ftrace, perf, and BPF. They connect block request tags to SCSI devices and raw protocol commands, which is useful when diagnosing queueing, target responses, protection information, and timeouts.

## Risks
The opcode map is explicit and can become incomplete as new SCSI commands are added. Dynamic CDB copies depend on `cmd->cmd_len` being valid. Sense extraction must tolerate absent or invalid sense buffers. Tracepoint output can include command payload details that may be sensitive in some environments.

## Test/build signals
Build signals include successful linking of `scsi_trace_parse_cdb()` and generated trace events. Runtime signals include readable decoded CDBs, correct host/channel/id/lun fields, done/timeout events with status and sense data, and `scsi_eh_wakeup` records during induced error handling.
