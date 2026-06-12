# Research: sources/linux/fs/afs/rxrpc.c

## Purpose
`rxrpc.c` owns the RxRPC transport socket and call lifecycle for kAFS. It opens the callback-manager socket, allocates and frees `afs_call` objects, sends client requests and server replies, receives data, handles asynchronous notifications, preallocates incoming callback calls, and maps RxRPC completion into AFS call states.

## Important APIs/Data Structures
- `afs_open_socket()` and `afs_close_socket()` bind/unbind the per-net AF_RXRPC socket.
- `afs_alloc_flat_call()`, `afs_put_call()`, `afs_deferred_put_call()`, and `afs_flat_call_destructor()` manage call memory and references.
- `afs_make_call()` starts outbound calls and sends request/write data.
- `afs_deliver_to_call()`, `afs_wait_for_call_to_complete()`, and `afs_extract_data()` drive receive-side unmarshalling.
- `afs_send_empty_reply()` and `afs_send_simple_reply()` respond to incoming cache-manager calls.
- `afs_charge_preallocation()` keeps an incoming call object charged to RxRPC accept.

## Control Flow
Socket open creates an IPv6 RxRPC datagram socket, sets security policy, binds AFS and YFS callback services, installs notification callbacks, listens, and charges incoming-call preallocation. Outbound calls begin with `rxrpc_kernel_begin_call()`, send request buffers and optional write iterators, then complete synchronously or asynchronously through notification callbacks. Receive delivery loops by call state, invoking the call type's `deliver()` function, queuing post-delivery work, aborting malformed/unsupported requests, or marking the call complete. Incoming callbacks are accepted from preallocated `afs_RXCMxxxx` calls, extract an opcode, route through `afs_cm_incoming_call()`, and continue with the selected callback operation.

## Dependencies
The file depends on AF_RXRPC kernel APIs, socket APIs, workqueues (`afs_wq`, `afs_async_calls`), AFS callback protocol routing, YFS service constants, key/security setup, tracepoints, and `struct afs_call` state helpers from `internal.h`.

## Integration Points
`main.c` allocates `afs_async_calls` and calls open/close during net namespace setup/teardown. Client RPC implementations allocate call types consumed here. Callback service code supplies `afs_cm_incoming_call()`. Server lookup uses RxRPC peer appdata through `afs_find_server()`. Operation code uses `afs_make_op_call()` from `internal.h` to connect selected endpoints to `afs_make_call()`.

## Risks
Call reference ownership is delicate, especially asynchronous calls with queued work and `drop_ref`. Socket shutdown waits for outstanding calls and must avoid notification races. Receive-state transitions must not double-complete calls or miss final ACKs. Preallocation failure can prevent incoming callbacks. Aborting with wrong RxRPC abort codes can confuse remote peers.

## Test/Build Signals
Build requires AF_RXRPC and callback service definitions. Runtime signals include successful binding to callback services, no outstanding-call leak on namespace exit, trace events for call allocation/send/receive/done, callback routing success, proper behavior under async fetch/store calls, malformed replies, remote aborts, and socket shutdown.
