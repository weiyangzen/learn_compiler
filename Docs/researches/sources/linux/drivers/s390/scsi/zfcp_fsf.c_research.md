# Research: sources/linux/drivers/s390/scsi/zfcp_fsf.c

## Purpose

`zfcp_fsf.c` implements Fibre Channel Support Function command creation, submission, timeout handling, response evaluation, and completion for zfcp. It is the main bridge between SCSI/FC/ERP logic and the QDIO hardware queues.

## Important APIs and Data Structures

Public entry points include status read posting, CT/ELS send, exchange config/port data, open/close port, open/close WKA port, close physical port, open/close LUN, FCP command submission, task management, abort, request dismissal, request ID completion, port speed conversion, FC Endpoint Security formatting, and link-down host updates.

The central data structures are `struct zfcp_fsf_req`, `struct fsf_qtcb`, FSF QTCB bottom variants, `struct zfcp_fsf_ct_els`, and QDIO request descriptors. The file owns `zfcp_fsf_qtcb_cache`, maps FSF commands to QTCB types, and uses request timers for normal, SCSI error, and ERP-bound commands.

## Control Flow

Most command functions take `qdio->req_q_lock`, reserve an SBAL, allocate an FSF request and QTCB, fill QTCB header/bottom fields, attach a handler, add data and ERP context, set timers, and call `zfcp_fsf_req_send()`. Submission adds the request to the request list, records timing, sends the QDIO buffers, and then treats asynchronous requests as unsafe to touch.

Completions arrive through `zfcp_fsf_reqid_check()`, which removes matching requests from the request list and calls `zfcp_fsf_req_complete()`. Completion evaluates protocol status, evaluates FSF status, invokes the command-specific handler, notifies ERP if attached, and either frees the request or completes a synchronous waiter. Status read buffers are special requests with no QTCB; their handler decodes unsolicited events and reposts status read work.

## Dependencies

The file depends on block tracing, timers, SCSI command APIs, FC ELS definitions, local FC helpers, debug tracing, QDIO buffer helpers, request-list management, diagnostics, ERP, SCSI transport update helpers, and memory pools from the adapter. It relies on QDIO for physical submission and on FSF protocol constants from `zfcp_fsf.h`.

## Integration Points

ERP issues exchange/open/close commands and is notified when ERP-bound FSF requests complete or time out. FC services issue CT and ELS commands through the generic helpers. SCSI I/O enters through `zfcp_fsf_fcp_cmnd()`, while SCSI error handling uses abort and task management helpers. Diagnostics are updated by exchange config/port handlers. QDIO interrupt handling calls `zfcp_fsf_reqid_check()` for response queue entries.

## Risks

The file has strict lifetime rules: after successful async submission, callers must not dereference the request because it may complete and be freed concurrently. Request IDs must be unique and correctly removed from the request list; unknown IDs trigger a panic because they imply possible memory corruption. FSF status handling controls recovery escalation, so missing a status can leave bad handles active or shut down too much. Scatterlist-to-SBAL packing, data division, protection data, timers, and request cleanup are all high-risk areas.

## Test and Build Signals

Build signals include QTCB layout checks, successful compilation against SCSI protection APIs, FC APIs, QDIO APIs, and block tracing. Runtime signals include successful adapter exchange, status read refill and event handling, CT/ELS completion callbacks, port and LUN open/close recovery, SCSI I/O completion with correct result and residuals, abort/TMF behavior under SCSI error handling, and request timeout paths triggering ERP. Fault tests should cover QDIO send failure, unknown request IDs, dismissed requests, link-down status, incomplete exchange data, and FC security errors.
