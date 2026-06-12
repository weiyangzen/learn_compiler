# Research: sources/linux/fs/smb/client/smb1transport.c

## Purpose
This file implements SMB1/CIFS transport helpers for allocating MID records, signing requests, sending synchronous and asynchronous requests, validating received SMB1 frames, and coalescing multi-response TRANS2 replies. It is the SMB1 counterpart to the common CIFS send/receive layer used by higher-level filesystem operations.

## Important APIs and Data Structures
`alloc_mid()` creates a `struct mid_q_entry` from an SMB1 header, initializes reference counting, callback state, the current task owner, command, MID, timing, and the initial `MID_REQUEST_ALLOCATED` state. `allocate_mid()` wraps allocation with SMB session-state checks and appends the MID to `server->pending_mid_q`.

`cifs_setup_async_request()` prepares an asynchronous request by setting the signing flag when required, allocating a MID, and calling `cifs_sign_rqst()`. `cifs_setup_request()` performs the same request signing path for synchronous requests, but uses `allocate_mid()` so the MID is immediately queued.

`SendReceiveNoRsp()`, `SendReceive2()`, and `SendReceive()` are public send helpers built around `struct smb_rqst`, `struct kvec`, `cifs_send_recv()`, and response-buffer ownership through `resp_buf_type`. `cifs_check_receive()` verifies SMB signatures when enabled and maps wire errors through `map_and_check_smb_error()`.

`checkSMB()` validates SMB1 response framing, protocol signature, RFC1001 length, word-count/bcc boundaries, and tolerated server quirks. `cifs_check_trans2()` uses `check2ndT2()` and `coalesce_t2()` to track and merge multi-part `SMB_COM_TRANSACTION2` responses.

## Control Flow
The normal synchronous path is: caller builds an SMB1 request buffer, `SendReceive()` validates input size/session/server pointers, wraps the buffer in an `smb_rqst`, calls `cifs_send_recv()`, copies response data into the caller buffer when requested, and frees the allocated response buffer. The lower-level setup path allocates a MID, validates session lifecycle state, signs the request, and queues the MID before transmission.

Receive validation starts by dumping a short response prefix, optionally verifying signatures, and then delegating SMB status mapping. Frame validation in `checkSMB()` handles too-short frames, partially missing byte counts from known server behavior, protocol signature checks, calculated-size comparisons, large-read bcc wraparound, and limited trailing data tolerance.

TRANS2 multi-response handling first checks whether the current response is incomplete. The first response is retained as the MID response buffer when a large buffer is available; later responses are copied into the target data area, update `DataCount`, BCC, and PDU length, and eventually mark `multiEnd` before dequeuing the MID.

## Dependencies
The file depends on CIFS core types from `cifsglob.h`, request and response helpers from `cifsproto.h`, SMB1 protocol definitions from `smb1proto.h`, SMB2 declarations for shared transport interfaces, signing helpers, MID queue primitives such as `release_mid()`, `delete_mid()`, `dequeue_mid()`, and response-buffer cleanup via `free_rsp_buf()`.

It also relies on kernel facilities for mempools, spinlocks, wait/task ownership, jiffies, endian/unaligned access, and tracing-style SMB EIO helper wrappers such as `smb_EIO1()`.

## Integration Points
Higher-level SMB1 operations call `SendReceive()` or `SendReceive2()` to send request buffers through the shared CIFS transport. The generic network receive path calls `checkSMB()` and `cifs_check_trans2()` to decide whether a frame is valid, whether it completes a MID, and whether additional TRANS2 responses must be awaited.

The signing path integrates with server security policy through `server->sign`, `SECMODE_SIGN_REQUIRED`, `cifs_sign_rqst()`, and `cifs_verify_signature()`. Reconnect behavior is triggered on signature failures when signing is not mandatory.

## Risks
The TRANS2 coalescing logic is sensitive to server-supplied offsets, counts, and total lengths. It validates several overflow and maximum-buffer cases, but malformed offset placement can still be a high-risk area because data is copied from one wire buffer into another.

Session-state checks return `-EAGAIN` for requests during setup or teardown unless the command is specifically allowed, so callers must handle retry behavior correctly. `SendReceive()` copies `resp_iov.iov_len` bytes into `out_buf` without local knowledge of the caller's destination capacity, relying on caller and transport buffer sizing contracts.

SMB1 compatibility exceptions in `checkSMB()` intentionally accept imperfect server behavior; changing them can regress older servers, while relaxing them further could admit malformed frames.

## Test and Build Signals
Build signals include successful compilation with CIFS/SMB1 support and availability of SMB signing, MID queue, and transport helpers. Runtime signals include successful signed and unsigned SMB1 request/response cycles, valid handling of no-response requests, rejection of bad RFC1001 lengths or protocol signatures, and successful coalescing of multi-part TRANS2 responses.

Targeted tests should exercise short-frame handling, bcc wraparound on large reads, overlong trailing data rejection, session setup/logoff exceptions in `allocate_mid()`, and signature verification behavior under required versus optional signing.
