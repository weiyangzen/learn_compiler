# Research: sources/linux/fs/dlm/midcomms.c

## Purpose
This file implements the DLM middle communication layer. It wraps lowcomms messages with protocol-version handling, per-node sequencing, ACK/retransmit tracking, FIN-based shutdown state, and packet dispatch to normal DLM message or recovery RPC receivers.

## Important APIs/Data Structures
`struct midcomms_node` tracks nodeid, negotiated version, send/receive sequence counters, unacked send queue, users count, shutdown waitqueue, and TCP-like state. `struct dlm_mhandle` tracks an outgoing message, optional 3.2 options header, sequence number, and ACK callback. Public APIs include `dlm_validate_incoming_buffer()`, `dlm_process_incoming_buffer()`, `dlm_midcomms_get_mhandle()`, `dlm_midcomms_commit_mhandle()`, `dlm_midcomms_add_member()`, `dlm_midcomms_remove_member()`, `dlm_midcomms_shutdown()`, `dlm_midcomms_close()`, and debug/raw-send helpers.

## Control Flow
Inbound lowcomms buffers are first length-validated, then parsed packet by packet. Version 3.1 packets are delivered directly after basic command checks. Version 3.2 packets can carry outer `DLM_OPTS` headers with sequence numbers; expected sequences are delivered to upper layers and counted for ACK thresholds, duplicate old sequences trigger ACK replay, and mismatches are ignored. Outbound version 3.2 messages are wrapped, sequenced, added to a send queue, and later removed by ACK processing. Membership add/remove updates a users count and drives ESTABLISHED, FIN_WAIT, CLOSE_WAIT, LAST_ACK, CLOSING, and CLOSED transitions.

## Dependencies
It depends on lowcomms for raw send, close, address, and retransmit operations; `memory.c` for `dlm_mhandle` allocation; DLM packet definitions; debugfs comms helpers; tracepoints; SRCU/RCU; atomic counters; and waitqueues.

## Integration Points
`rcom.c` and normal lock message senders obtain midcomms handles and commit packets through this layer. `lowcomms.c` calls the validation and processing entry points for received bytes. `member.c` informs midcomms when a node becomes or stops being a lockspace member. Debugfs can inspect node state and send raw messages through exported helpers.

## Risks
The version negotiation and 3.2 sequence protocol are sensitive to ordering: ACKs can arrive while a message handle is still being committed, so RCU coverage is required. Shutdown state transitions must coordinate active and passive FIN flows with membership users. Unsupported or malformed outer/inner commands must be rejected without advancing sequence state incorrectly. Send queues are unbounded by design, so pathological peers can create memory pressure.

## Test/Build Signals
Build signals include packet type and tracepoint compatibility. Runtime signals include version detection logs, no sequence-mismatch logs under normal traffic, ACKs draining the send queue, retransmission after lowcomms errors for 3.2 nodes, clean shutdown to `DLM_CLOSED`, and valid processing of both 3.1 direct packets and 3.2 `DLM_OPTS` packets.
