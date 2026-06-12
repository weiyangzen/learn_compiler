# Research: sources/linux/include/trace/events/intel-sst.h

## Purpose
`intel-sst.h` defines Intel SST audio DSP IPC tracepoints for message headers and mailbox data access.

## Important APIs/data structures
- `TRACE_SYSTEM` is `intel-sst`.
- Trace events: `sst_ipc_msg_tx`, `sst_ipc_msg_rx`, `sst_ipc_inbox_rdata`, `sst_ipc_inbox_wdata`, `sst_ipc_outbox_rdata`, `sst_ipc_outbox_wdata`, `sst_ipc_inbox_read`, `sst_ipc_inbox_write`, `sst_ipc_outbox_read`, `sst_ipc_outbox_write`
- Event classes/templates: `sst_ipc_msg`, `sst_ipc_mailbox`, `sst_ipc_mailbox_info`
- Event classes cover IPC tx/rx message values, mailbox read/write words, and mailbox operation offset/size metadata.

## Control flow
Intel SST IPC code emits message traces around command send/receive and mailbox traces around inbox/outbox data movement.

## Dependencies
- Direct includes: `linux/types.h`, `linux/ktime.h`, `linux/tracepoint.h`, `trace/define_trace.h`
- Includes `linux/types.h`, `linux/ktime.h`, and `linux/tracepoint.h`; payloads come from SST IPC/mailbox code.

## Integration points
Used by Intel SST audio drivers to debug DSP firmware IPC and mailbox interactions.

## Risks
Mailbox data traces can be verbose and may expose firmware protocol payloads; offsets/sizes must be interpreted with the SST ABI.

## Test/build signals
Build signal is SST driver tracepoint prototype matching; runtime signal is `events/intel-sst/*` while audio DSP IPC is active.
