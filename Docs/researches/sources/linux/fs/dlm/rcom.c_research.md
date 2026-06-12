# Research: sources/linux/fs/dlm/rcom.c

## Purpose
This file implements DLM recovery communications, the RPC-like messages used during lockspace recovery to exchange status, directory names, master lookups, and recovered lock copies.

## Important APIs/Data Structures
Key outbound APIs are `dlm_rcom_status()`, `dlm_rcom_names()`, `dlm_send_rcom_lookup()`, `dlm_send_rcom_lock()`, and `dlm_send_ls_not_ready()`. Inbound dispatch is `dlm_receive_rcom()`. It serializes `struct dlm_rcom`, `struct rcom_status`, `struct rcom_config`, `struct rcom_slot`, and `struct rcom_lock` into midcomms or stateless lowcomms messages.

## Control Flow
Creation helpers fill common rcom headers with lockspace ID, sender nodeid, command, type, sequence, and length. Synchronous status/name callers set a unique reply ID, send a request, wait through `dlm_wait_function()`, and retry on timeout. Status replies carry recovery status and lockspace config; names replies carry directory master names; lookup replies carry the resource's new master; lock replies carry recovered remote IDs/results. `dlm_receive_rcom()` gates messages by recovery stop state, reply sequence, and stage barriers before dispatching to the type-specific handler.

## Dependencies
It depends on midcomms/lowcomms send paths, recovery wait/status helpers, member slot helpers, directory lookup/copy helpers, lock recovery copy helpers, DLM errno conversion, and lockspace configuration fields.

## Integration Points
`recover.c` uses rcom status, lookup, and lock-copy APIs during barriers and remastering. `recoverd.c` triggers directory recovery that uses names rcoms. `member.c` and `recover.c` consume slot/config data returned in status replies. Midcomms dispatches incoming `DLM_RCOM` packets here.

## Risks
Recovery messages must be ignored when they belong to an old recovery sequence or a later recovery stage has not been reached. Config mismatch detection protects lockspaces with incompatible LVB lengths or flags. Synchronous waits can spin through timeout/retry loops, so missed replies or bad sequence IDs can prolong recovery. Lock-copy payload length must include optional LVB data and be validated before use.

## Test/Build Signals
Build signals include all rcom type constants and helper declarations resolving. Runtime signals include successful status reply config checks, correct stage-gated ignore logs for stale messages, names replies rebuilding directories, lookup replies clearing recover IDs, lock-copy replies advancing `ls_recover_locks_in`, and `-ESRCH` status replies being treated as remote lockspace-not-ready instead of fatal failure.
