# Research: sources/linux/fs/smb/client/transport.c

## Purpose
This file implements core SMB client transport behavior: socket/RDMA sends, MID request lifecycle, credit throttling, synchronous and asynchronous request dispatch, compound request handling, response waiting, reconnect signaling, channel selection, and optimized read receive paths.

## Important APIs/Data Structures
- MID lifecycle helpers: `cifs_wake_up_task()`, `__release_mid()`, `delete_mid()`, `cifs_sync_mid_result()`, and compound callbacks.
- Send helpers: `smb_send_kvec()`, `smb_rqst_len()`, `__smb_send_rqst()`, and `smb_send_rqst()`.
- Credit helpers: `wait_for_free_request()`, internal `wait_for_free_credits()`, `wait_for_compound_request()`, and `cifs_wait_mtu_credits()`.
- Request APIs: `cifs_call_async()`, `compound_send_recv()`, and `cifs_send_recv()`.
- Receive/discard APIs: `wait_for_response()`, `cifs_discard_remaining_data()`, and `cifs_readv_receive()`.
- Key structures are externally defined SMB client types including `TCP_Server_Info`, `mid_q_entry`, `smb_rqst`, `cifs_ses`, `cifs_credits`, and `cifs_io_subrequest`.

## Control Flow
Sending starts by obtaining credits, locking the server send path, setting up one or more MID entries through protocol-specific callbacks, adding them to the pending MID queue, and calling `smb_send_rqst()`. `smb_send_rqst()` optionally compresses or encrypts the request, then `__smb_send_rqst()` emits an RFC1002 length marker and request vectors while signals are blocked to avoid partial sends. Partial sends trigger reconnect.

Synchronous compound operations wait for responses on each MID, cancel outstanding waits on interruption, validate MID states, call protocol-specific `check_receive`, and transfer response buffers to the caller when requested. Asynchronous calls install receive/callback handlers and return after successful send. Receive-side read handling reads the response header into the small buffer, handles expired sessions or pending statuses, validates data offsets/lengths, streams file data into the target iterator, and discards any trailing bytes.

## Dependencies
The file depends on kernel socket, waitqueue, freezer, signal, task work, iterator, and memory-pool APIs. SMB-specific dependencies include `cifsglob.h`, `cifsproto.h`, `cifs_debug.h`, `smb2proto.h`, `smbdirect.h`, `compress.h`, server operation vectors, tracepoints, and credit/MID helpers defined elsewhere.

## Integration Points
This is the central transport integration layer used by higher-level SMB operations. It delegates protocol-specific request setup, transform creation, receive validation, credit extraction, read data offsets, read lengths, cancellation, and reconnect handling to `server->ops`. It also integrates with SMB Direct RDMA, compression, encryption transforms, multichannel selection through `cifs_pick_channel()`, and SMB 3.1.1 preauthentication hash updates during negotiate/session setup.

## Risks
- Credit accounting is concurrency-sensitive; missing credit returns or stale reconnect instances can deadlock or overload a server.
- MID state transitions must be synchronized with the demultiplex thread and callbacks; double-free or leaked response buffers are primary hazards.
- Partial socket sends can desynchronize SMB framing, so reconnect signaling is required when total bytes sent differ from the RFC1002-framed length.
- Compound request cancellation changes callbacks and credit ownership mid-flight, making interruption paths high risk.
- Read receive validates offsets and lengths, but malformed server responses still rely on correct discard/dequeue behavior to keep the stream aligned.

## Test/Build Signals
Build signals include successful compilation with TCP, RDMA, compression, and SMB2/SMB3 operation callbacks. Runtime signals should include sync and async SMB calls, compound create/query/close sequences, credit starvation and timeout tests, reconnect after forced partial-send/socket failure, signal interruption during waits, multichannel load selection, encrypted and compressed sends, SMB Direct sends, and large read paths including malformed/short response handling.
