# Research: sources/linux/fs/dlm/requestqueue.c

## Purpose
This file stores normal DLM messages that arrive while a lockspace is stopped for recovery and replays or purges them after recovery.

## Important APIs/Data Structures
`struct rq_entry` stores list linkage, the low 32 bits of the recovery sequence, sender nodeid, and a copied `struct dlm_message` with variable extra payload. Public APIs are `dlm_add_requestqueue()`, `dlm_process_requestqueue()`, and `dlm_purge_requestqueue()`.

## Control Flow
Receive paths call `dlm_add_requestqueue()` while `LSFL_RECV_MSG_BLOCKED` is active. After recovery re-enables locking, `dlm_process_requestqueue()` drains entries under `ls_requestqueue_lock`, calls `dlm_receive_message_saved()` for each saved message, clears receive blocking when empty, and aborts if locking stops again. `dlm_purge_requestqueue()` removes stale messages, always dropping directory operations and messages from removed nodes.

## Dependencies
It depends on DLM message layout, membership removal checks, directory mode checks, errno conversion for logging, and lock receive helpers.

## Integration Points
`member.c` activates the queue during `dlm_ls_stop()`. `recoverd.c` purges stale entries before `DONE` and drains the remaining queue after enabling locking. Normal receive code waits for this queue to drain before handling fresh messages.

## Risks
The copied extra payload length is derived from the message header and must match the actual received buffer. Replay ordering matters because saved replies/requests can reference pre-recovery resource state. Purge policy must be conservative enough to prevent stale directory lookups while retaining valid non-directory messages.

## Test/Build Signals
Build signals include `dlm_receive_message_saved()` and message constants resolving. Runtime signals include queued messages during recovery, directory requests purged after directory rebuild, remaining messages replayed in order, and `LSFL_RECV_MSG_BLOCKED` cleared only when the queue is empty.
