# Research: sources/linux/fs/smb/server/ksmbd_work.h

## Purpose
This header defines the per-SMB-request work object and its supporting APIs. It is the shared contract between connection handling, command dispatch, response construction, async cancellation, and file-operation tracking.

## Important APIs/Data Structures
`struct ksmbd_work` carries connection/session/tree pointers, request and response buffers, auxiliary read list, iovec state, compound request/response offsets, compound FIDs/SID, saved credentials, granted credits, response size, transform buffer, state flags, async/cancel metadata, workqueue node, request list nodes, and file pointer list node. `struct aux_read` tracks separately allocated read payload buffers. Inline helpers return current/next SMB2 request or response buffers adjusted past the 4-byte RFC header.

## Control Flow
The header defines states `KSMBD_WORK_ACTIVE`, `KSMBD_WORK_CANCELLED`, and `KSMBD_WORK_CLOSED`. Callers allocate a work object, fill request context, queue it, build response iovecs, and free it after send/cleanup. Inline buffer helpers use stored compound offsets to navigate multi-command SMB2 messages.

## Dependencies
It depends on kernel ctype/workqueue headers, list and kvec types through includes, and forward declarations for connection, session, and tree-connect objects.

## Integration Points
Connection code uses request entries for in-flight accounting. Command handlers use session/tcon pointers, compound offsets, credits, cancellation state, and iovec pinning APIs. Async support uses `async_id`, cancel arguments, and async list entries.

## Risks
Pointer arithmetic assumes response/request buffers include the RFC header and that compound offsets are validated elsewhere. State and list nodes are manipulated by multiple paths, so cancellation and completion must coordinate carefully.

## Test/Build Signals
Build signals are structure field compatibility with all command handlers. Runtime signals include compound request processing, async cancellation, encrypted response transform handling, and correct current/next buffer addressing.
